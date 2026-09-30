# Emulating Shared Bidirectional Bandwidth with `tc`

> [!NOTE]
> This page documents an experimental proof of concept. It is not currently an NSE2 feature and does not implement a complete half-duplex radio or MAC model.

## Overview

NSE2 normally applies bandwidth limits independently to each traffic direction. A symmetric 1 Mbit/s contact may therefore allow approximately 1 Mbit/s in each direction at the same time.

For links where uplink and downlink share the same communication resource, this can be too optimistic. The proof of concept below routes both directions through a single HTB hierarchy so that they share one aggregate bandwidth limit.

The example provides:

- one shared 1 Mbit/s bandwidth limit;
- separate one-way delay and loss settings for each direction;
- a two-node Docker Compose topology;
- no `tc` configuration on the peer node.

It approximates shared channel capacity, but does not enforce strict direction-at-a-time transmission. It does not model turnaround time, scheduling, contention, modulation, coding, or retransmission behavior.

## Relationship to NSE2

In an NSE2 contact plan, `=` applies the same link properties in both directions. It does not make both directions share one bandwidth budget. Independent egress qdiscs can still each provide the configured rate.

A shared-bandwidth link requires both traffic directions to pass through the same scheduler. This proof of concept uses plain Docker Compose and configures the scheduler manually. It does not use `nse2_contacts`.

Integrating this approach into NSE2 would require coordination with the qdiscs managed by `nse2_contacts`. Applying both configurations independently to the same packet path may cause one configuration to bypass or conflict with the other.

## Design

`netem` operates on a device's transmit path. A `netem` qdisc on `eth0` can therefore shape outgoing traffic, but not traffic arriving on `eth0`.

This example uses:

1. `clsact` filters on the ingress and egress paths of `eth0`;
2. an IFB device that provides an egress queue for redirected packets;
3. one shared HTB parent class for the aggregate bandwidth limit;
4. separate child classes and `netem` qdiscs for each direction;
5. packet marks to classify traffic and prevent redirection loops.

Both directions are redirected into the same IFB/HTB hierarchy:

```text
ground application
    | outbound: eth0 egress -> mark 0x1 -> IFB -> HTB class 1:10 -> netem
    |                         -> IFB re-injection -> forward via eth0 -> satellite
    |
    | inbound:  satellite -> eth0 ingress -> mark 0x2 -> IFB
                              -> HTB class 1:20 -> netem -> ground application
```

The `ground` node owns the shaper. The `satellite` node has no `tc` configuration.

Outbound packets are reinjected through the IFB receive path and routed back through `eth0`. IP forwarding must therefore be enabled and strict reverse-path filtering disabled in the `ground` container.

An alternative implementation could use a dedicated inline router between the application nodes. This provides a clearer link boundary, but requires an additional node, two routed network segments, and explicit endpoint routing.

## Example Configuration

The proof of concept uses:

| Parameter | Value |
|---|---|
| Ground address | `172.28.0.2` |
| Satellite address | `172.28.0.3` |
| Shared bandwidth | `1 Mbit/s` |
| Ground-to-satellite delay | `200 ms` |
| Satellite-to-ground delay | `200 ms` |
| Optional ground-to-satellite loss | `1%` |

Traffic is classified as follows:

| Direction | Hook | Mark | HTB class | `netem` qdisc |
|---|---|---:|---|---|
| Ground to satellite | `eth0` egress | `0x1` | `1:10` | `110:` |
| Satellite to ground | `eth0` ingress | `0x2` | `1:20` | `120:` |

The child classes can borrow up to the 1 Mbit/s parent ceiling. HTB does not guarantee an exact 50/50 split between active directions.

## Requirements

- Linux host with Docker and Docker Compose.
- IFB kernel module available on the host.
- Container image with `iproute2`, `ethtool`, and `iperf3`.
- Privileged container or equivalent network capabilities.
- Unused Docker subnet `172.28.0.0/24`.

Load the IFB module on the host:

```bash
sudo modprobe ifb numifbs=1
```

The container creates its own `ifb0` inside its network namespace.

The example was tested with Alpine 3.20. On the tested setup, the `flower` classifier did not support `skb_mark`, so `fw` is used to classify marked packets.

## Create the Topology

Create `compose.yaml`:

```yaml
services:
  ground:
    image: alpine:3.20
    container_name: ground
    privileged: true
    command: >
      sh -c "apk add --no-cache iproute2 iperf3 ethtool &&
             sleep infinity"
    networks:
      lab:
        ipv4_address: 172.28.0.2

  satellite:
    image: alpine:3.20
    container_name: satellite
    privileged: true
    command: >
      sh -c "apk add --no-cache iproute2 iperf3 ethtool &&
             sleep infinity"
    networks:
      lab:
        ipv4_address: 172.28.0.3

networks:
  lab:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.0.0/24
```

Start the containers:

```bash
docker compose up -d
docker exec ground ip -br addr show eth0
docker exec satellite ip -br addr show eth0
```

Check the unshaped baseline:

```bash
docker exec ground ping -c 3 172.28.0.3
```

## Configure the Shared Shaper

Run the following script from the directory containing `compose.yaml`. Run the cleanup commands before reapplying the configuration.

```bash
docker exec -i ground sh -s <<'SHAPER'
#!/bin/sh
set -e

SATELLITE_IP=172.28.0.3
RATE=1mbit
DELAY=200ms

# The IFB egress path re-injects packets as received traffic. Outbound packets
# are routed back out eth0; disable strict RPF for that path.
sysctl -w net.ipv4.ip_forward=1
sysctl -w net.ipv4.conf.all.rp_filter=0

# Avoid large veth offload aggregates at low emulated rates.
ethtool -K eth0 gro off gso off tso off lro off 2>/dev/null || true

# Create IFB in this container's network namespace (module loaded on host).
ip link add ifb0 type ifb
ip link set ifb0 up
sysctl -w net.ipv4.conf.ifb0.rp_filter=0

# clsact gives eth0 ingress and egress filter hooks. The IFB root qdisc below
# is the *single* shared queue hierarchy for both directions.
tc qdisc replace dev eth0 clsact
tc qdisc replace dev ifb0 clsact
tc qdisc replace dev ifb0 root handle 1: htb default 10

tc class replace dev ifb0 parent 1: classid 1:1 htb rate "$RATE" ceil "$RATE"
tc class replace dev ifb0 parent 1:1 classid 1:10 htb rate 1kbit ceil "$RATE" prio 0
tc class replace dev ifb0 parent 1:1 classid 1:20 htb rate 1kbit ceil "$RATE" prio 0

tc qdisc replace dev ifb0 parent 1:10 handle 110: netem delay "$DELAY"
tc qdisc replace dev ifb0 parent 1:20 handle 120: netem delay "$DELAY"

# Classify by skb mark on the one shared HTB root.
tc filter add dev ifb0 parent 1: protocol ip prio 10 \
  handle 0x1/0xff fw classid 1:10
tc filter add dev ifb0 parent 1: protocol ip prio 20 \
  handle 0x2/0xff fw classid 1:20

# Outbound: marked return packets pass; fresh packets for the satellite are
# marked and sent to the shared IFB queue.
tc filter add dev eth0 egress protocol ip prio 10 \
  handle 0x1/0xff fw action pass
tc filter add dev eth0 egress protocol ip prio 20 \
  flower dst_ip "$SATELLITE_IP/32" \
  action skbedit mark 0x1 \
  action mirred egress redirect dev ifb0

# Inbound: marked packets pass; fresh IPv4 packets from the lab subnet are
# marked and sent to the same IFB queue.
tc filter add dev eth0 ingress protocol ip prio 10 \
  handle 0x2/0xff fw action pass
tc filter add dev eth0 ingress protocol ip prio 20 \
  flower src_ip 172.28.0.0/24 \
  action skbedit mark 0x2 \
  action mirred egress redirect dev ifb0

# Important: do not add clsact egress redirect filters to ifb0 here.
# On the tested kernel, ifb0's tc egress hook runs before its root qdisc;
# redirecting there steals packets before HTB/netem can process them.

tc -s qdisc show dev ifb0
SHAPER
```

The marks serve two purposes:

- `0x1` and `0x2` select the direction-specific HTB classes.
- Already processed packets bypass the redirect filters when they return to `eth0`.

Do not add an egress redirect filter to `ifb0`. On the tested kernel, the IFB egress hook ran before the root qdisc, causing redirected packets to bypass HTB and `netem`. Verify this behavior when using a different kernel or `iproute2` version.

## Verify the Configuration

Start an `iperf3` server on both nodes:

```bash
docker compose exec -d satellite iperf3 -s -p 5201
docker compose exec -d ground iperf3 -s -p 5202
```

### Delay

The expected round-trip time is approximately 400 ms:

```bash
docker compose exec ground ping -c 5 172.28.0.3
```

### Single Direction

Offer more traffic than the shared 1 Mbit/s limit:

```bash
# Ground -> satellite
docker compose exec ground \
  iperf3 -c 172.28.0.3 -p 5201 -u -b 2m -t 10

# Satellite -> ground
docker compose exec satellite \
  iperf3 -c 172.28.0.2 -p 5202 -u -b 2m -t 10
```

With only one active direction, the receiver should observe a rate close to the parent limit.

### Both Directions

Run one flow in each direction:

```bash
docker compose exec -d ground sh -c \
  'iperf3 -c 172.28.0.3 -p 5201 -u -b 2m -t 20 > /tmp/ground-to-satellite.txt 2>&1'
docker compose exec -d satellite sh -c \
  'iperf3 -c 172.28.0.2 -p 5202 -u -b 2m -t 20 > /tmp/satellite-to-ground.txt 2>&1'

# Wait for both tests and any queued packets to drain, then inspect results.
sleep 50
docker compose exec ground sh -c 'cat /tmp/ground-to-satellite.txt'
docker compose exec satellite sh -c 'cat /tmp/satellite-to-ground.txt'
```

The sum of both received rates should remain close to the shared parent rate. The exact split depends on the workload and HTB scheduling.

Inspect the counters with:

```bash
docker compose exec ground tc -s class show dev ifb0
docker compose exec ground tc -s qdisc show dev ifb0
docker compose exec ground tc -s filter show dev eth0 ingress
docker compose exec ground tc -s filter show dev eth0 egress
```

Both classes, `1:10` and `1:20`, should report traffic.

UDP is useful for this test because the offered rate is explicit. TCP sender statistics may include data that remains queued after the sender has finished.

## Optional Direction-Specific Loss

Add 1% loss in the ground-to-satellite direction:

```bash
docker compose exec ground tc qdisc replace dev ifb0 parent 1:10 \
  handle 110: netem delay 200ms loss 1%
```

Remove the loss again:

```bash
docker compose exec ground tc qdisc replace dev ifb0 parent 1:10 \
  handle 110: netem delay 200ms
```

## Cleanup

Remove the qdiscs and IFB device:

```bash
docker compose exec ground sh -c '
  tc qdisc del dev eth0 clsact 2>/dev/null || true
  tc qdisc del dev ifb0 root 2>/dev/null || true
  tc qdisc del dev ifb0 clsact 2>/dev/null || true
  ip link del ifb0 2>/dev/null || true
'
```

Stop the Compose project:

```bash
docker compose down
```

The IFB device and sysctl changes are local to the `ground` container's network namespace.

## Reference Results

The following results were observed with a Docker bridge, Alpine 3.20, a 1 Mbit/s parent rate, and 200 ms delay per direction:

| Test | Observed result |
|---|---:|
| Baseline ping | 0.08 ms |
| Shaped ping | 400.20 ms average |
| One 2 Mbit/s UDP flow | 954 kbit/s received |
| Two simultaneous 2 Mbit/s UDP flows | 482 + 482 kbit/s received |
| Ground-to-satellite `netem loss 1%` | 3 of 432 datagrams lost |

The two simultaneous flows shared approximately the same aggregate bandwidth that was available to one flow.

Exact results depend on packet size, HTB burst and quantum settings, kernel scheduling, queue length, and test duration. A production configuration should tune the child rates, `quantum`, `burst`, and `cburst` instead of relying on the minimal values used by this proof of concept.

## NSE2 Integration Considerations

Native NSE2 support would need to define:

- which node or router owns the shared scheduler;
- how two directed contacts map to one HTB parent;
- how delay and loss remain direction-specific;
- how links are classified when nodes have multiple interfaces or peers;
- how contact activation and deactivation update the shared hierarchy;
- how shared qdiscs interact with ordinary NSE2 contacts;
- how IFB devices, marks, forwarding, and cleanup are managed;
- which kernel and `iproute2` combinations are supported;
- whether the model represents only shared bandwidth or also MAC-level behavior.

The link semantics and ownership model should be defined before integrating this approach with `nse2_contacts`.

## References

- [Ubuntu traffic-shaping guide](https://ubuntu.com/server/docs/how-to/networking/traffic-shaping-tc-cake)
- https://man7.org/linux/man-pages/man8/tc-netem.8.html
- https://man7.org/linux/man-pages/man8/tc-htb.8.html
- https://man7.org/linux/man-pages/man8/tc-fw.8.html
- https://man7.org/linux/man-pages/man8/tc.8.html