# Week 5 assignment — Put a limit on the tunnel

Student ID (last 4 digits only): **1953**

## 1. Analysis: the loop

**How I made the loop.** With the finished lab program (`tunnel_v1.p4` on both switches), I
dumped s2's `MyIngress.myTunnel_exact` table, found the entry for key 3 (handle `0x2`), and
changed its port from 3 to 1:

```
./p4cli s2 table_dump MyIngress.myTunnel_exact
./p4cli s2 table_modify MyIngress.myTunnel_exact MyIngress.myTunnel_forward 2 1
```

Now s1 sends tunnel exit 3 to s2 (port 2) and s2 sends it back to s1 (port 1). I sent one
tunnelled packet from h1: `h1 python3 send.py 10.53.0.3 "loop" --tunnel 3`.

**What the logs showed** (`evidence/loop-before.txt`): "Processing packet received" lines

| | s1 | s2 |
|---|---|---|
| before sending | 1 | 1 |
| just after sending | 75 | 75 |
| 5 s later | 1301 | 1301 |

Both counts kept growing: about 1226 more passes per switch in 5 seconds (roughly 245 per
second each), all from **one** packet. It never stops
by itself; I had to `exit` Mininet.

**Does IPv4's TTL stop it? No, for two reasons.**

1. The tunnelled packet never uses the IPv4 path. In the ingress, a valid tunnel header sends
   it to `myTunnel_exact`, and `myTunnel_forward` only sets the egress port. Nothing touches
   the TTL, so the inner TTL stays 64 on every pass.
2. Even a plain IPv4 loop would not stop. `ipv4_forward` does `ttl = ttl - 1` but never
   checks the value. `ttl` is `bit<8>`, so when it is 0 the subtraction wraps round to 255
   and the packet carries on. A real router drops a packet whose TTL reaches 0 (and sends ICMP
   Time Exceeded); this program has no such check, so TTL here is only a counter.

## 2. Design: the hop limit

| Choice | Decision | Why |
|---|---|---|
| Size | 8 bits (`bit<8> hop_limit`) | Same as IPv4 TTL and IPv6 Hop Limit. 255 is far more than any path here needs, and 1 byte keeps the header small. |
| Position | At the **end** of `myTunnel_t`, after `dst_id` | The first 4 bytes (`proto_id`, `dst_id`) stay exactly where old switches expect them, so an old switch can still read the exit and forward. (Section 5 shows what this does *not* fix.) |
| Starting value | 8 (`send.py --hops`, default 8) | The longest real path is 2 switches (h1–s1–s2–h2). 8 leaves room for the network to grow a few switches but caps a loop at 8 switch passes. |
| Where decremented | In `MyIngress`, at every switch, before `myTunnel_exact` | Every switch that forwards the packet spends one hop, wherever the loop is. |
| At the limit | If `hop_limit <= 1` the switch drops the packet; otherwise it decrements and forwards | Like a router's TTL check: a packet arriving with 1 left would leave with 0, so drop it here. `<= 1` also catches a sender that wrongly sends 0, so it can't wrap to 255. |

**Other parts that had to agree:** the parser and deparser need no new code, because
`extract`/`emit` use the header definition, which is now 5 bytes. The hosts are a separate
program, so `send.py` and `receive.py` had to get the same field in the same place, or they
would read the IPv4 header one byte off.

## 3. Implementation

- `tunnel.p4`: `hop_limit` added to `myTunnel_t`; the tunnel branch of `MyIngress` now drops
  at `hop_limit <= 1`, otherwise decrements and applies `myTunnel_exact`. The IPv4 path is
  unchanged.
- `send.py`: `MyTunnel` gets `ByteField("hop_limit", 8)`; new `--hops H` option (1–255,
  checked) sets it.
- `receive.py`: same field added; the output line now shows `hop_limit=…`.
- `tunnel_v1.p4`: the finished lab program, kept unchanged as the "old" switch for section 5.

Not visible in the diff: the header is now 5 bytes, so the IPv4 header behind it starts one
byte later. That is why both hosts had to change, and it is the cause of what happens in 5a.

## 4. Evidence: it works

From `evidence/delivery.txt`:

- `--tunnel 2` → h2: `Received (tunnelled, dst_id=2, hop_limit=6) from 10.53.0.1 to 10.53.0.2, TTL 64: 'hello h2'`
- `--tunnel 3` → h3: `Received (tunnelled, dst_id=3, hop_limit=6) from 10.53.0.1 to 10.53.0.3, TTL 64: 'hello h3'`
- Hop limit 8 → 6: s1 and s2 each spent one, as designed. The inner TTL is still 64 because the
  tunnel path doesn't touch IPv4.
- `h1 ping -c 2 h3`: 2 packets transmitted, 2 received, 0% packet loss, so plain IPv4 still works.

From `evidence/loop-after.txt` (same loop as section 1, new program):

| | s1 | s2 |
|---|---|---|
| before sending | 604 | 604 |
| just after sending | 608 | 608 |
| 5 s later | 608 | 608 |

(The log files keep lines from earlier runs, so only the differences matter.)

Expected from the design: s1 8→7, s2 7→6, s1 6→5, s2 5→4, s1 4→3, s2 3→2, s1 2→1, s2 sees 1 and
drops it. That is **8 switch passes (4 on s1, 4 on s2)**. My counts went up by exactly 4 on
each switch and then stayed the same, so the result matches the design.

## 5. Evaluation

**a) Mixed rollout** (`evidence/mixed.txt`; s1 = new `tunnel.p4`, s2 = old `tunnel_v1.p4`)

*Prediction (before running):* the old s2 reads a 4-byte tunnel header. Because `proto_id` and
`dst_id` are in the same place, it will still find the right exit and forward to h2. But it
thinks the IPv4 header starts at my `hop_limit` byte, one byte too early. It will not
decrement the hop limit, so in the loop only s1 spends hops and the loop should last about
twice as long.

*What happened:*
- Delivery to h2: `logs/h2.txt` printed **nothing** (only "Listening on h2-eth0..."), but the
  tcpdump on h2 shows the packet **did arrive**: `1212 0800 0002 07 45 …`. The hop limit was
  `07`: s1 decremented it, the old s2 did not.
- Loop: s1 609 → 617 (**+8**), s2 609 → 616 (**+7**), = 15 passes, then it stopped (same
  counts 5 s later). Only s1 spends hops, so the loop lasted about twice as long as with two
  new switches (8 passes), as predicted. The hop limit still ends the loop as long as at least
  one switch on the loop is upgraded.

*Why, byte by byte:* s2's `MyComputeChecksum` sees a "valid" IPv4 header (one byte off) and
writes a fresh checksum into what it thinks is bytes 10–11 of IPv4. Those are really
byte 9 (**protocol**, 17 = UDP) and the high byte of the real checksum. With protocol no
longer 17, the packet is not UDP any more, so `receive.py` (which only prints UDP port 4321)
ignores it. The capture confirms it: the IPv4 protocol byte arrived as `0c` (12) instead of
`11` (17), and the checksum field as `665f`. So putting the new field at the
end kept forwarding working but **silently corrupted** the packet, which is worse than a
clean drop.

**b) Safe rollout of a header change**

| Option | How | Mixed network | Weakness |
|---|---|---|---|
| Append field at the end (what I did) | Old fields keep their offsets | Old switch forwards, but misparses what follows and corrupts it (5a) | Silent corruption |
| New EtherType for v2 (e.g. 0x1213) | v2 header gets its own EtherType | Old switch doesn't recognise it, so its parser accepts with no tunnel/IPv4 header and ingress drops it: a clean, visible failure | Needs a second EtherType and parser state |
| Version field in the header | Switches select on version | Works well, but only if v1 already had a version field (ours didn't) | Must be designed in from the start |

**My proposal:** new EtherType, in two phases. (1) Upgrade every switch to a program that
understands *both* 0x1212 (old) and the new type. Senders keep using the old one, so nothing
changes for traffic. (2) Once every switch is upgraded and tested, switch the hosts to the new
type. At no point does an old switch see a header it misreads. Future headers should start
with a version field so the next change is easier.

**c) Data-plane vs control-plane loop protection**

- *Hop limit (data plane)* catches a loop from **any** cause, at run time: a hand-typed
  `table_modify` like in C1, a bug in the controller, a transient loop during a route update.
  But it only limits the damage: the packet still loops up to 8 times, and it doesn't say
  *why* or *which* entry is wrong.
- *`check_paths()` (control plane, Week 3)* catches a loop **before** any packet suffers, and
  can name the bad route. But it only checks the configuration it knows about. It would
  not see C1's loop, because I changed the switch directly, bypassing the controller. It also
  can't see a switch whose table differs from what was planned.
- Real networks use both: the control plane prevents most loops and explains them; the data
  plane is the safety net that stops a packet circulating forever when something slips through.

**d) Cost on a hardware switch at line rate**

Small. Parsing 1 more byte, one comparison and one subtract-by-1 are simple operations that
fit in one match-action stage, like TTL handling, which switches already do at line rate. No
new table or memory is needed; it uses 8 more bits of packet header vector. The real costs
are 1 extra byte on every tunnelled packet (about 1.5% on a minimum 64-byte frame, less on
big ones) and the IPv4 header no longer starting on an even byte, which some hardware parsers
handle less efficiently. Throughput shouldn't drop as long as the program still fits in the
pipeline's stages.

## AI use

I used Claude (Anthropic) to explain the assignment and draft the hop-limit design and the code changes. I ran all the experiments myself, and the results come from my own evidence files. I can explain every change.

## Evidence files

| File | What it shows |
|---|---|
| `evidence/loop-before.txt` | The loop with your finished lab program: pass counts growing |
| `evidence/delivery.txt` | Tunnelled delivery with the hop limit, and a plain ping |
| `evidence/loop-after.txt` | The same loop with your hop limit: pass counts that stop |
| `evidence/mixed.txt` | The mixed rollout: s1 new, s2 old |
