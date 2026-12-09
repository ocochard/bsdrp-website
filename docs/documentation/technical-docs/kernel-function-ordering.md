---
title: Kernel function ordering
description: How the placement of kernel functions in memory changes router throughput, and how to fix it by ordering them at link time
---

This page explains a performance problem found while benchmarking BSDRP 2.4,
and the fix: **ordering the kernel functions** so that the code a router runs
for every packet sits together in memory. No line of the kernel's C code
changes; only where each function is placed in memory. On the lab machines this
made firewalling up to 34% faster than the stock BSDRP 2.4 kernel.

!!! note "Status"
    BSDRP 2.4 release images ship the stock kernel, without function
    ordering. The BSDRP development tree enables it for amd64, together with
    the iflib setting described in [Measurements](#measurements), for the
    release after 2.4. A second method, letting the linker order the
    functions from a call graph, is being evaluated: see [A second method:
    ordering by call graph](#a-second-method-ordering-by-call-graph). A
    call graph merged from three machines did worse than the APU2-only
    graph: see [One call graph for three
    machines](#one-call-graph-for-three-machines). Building pf into the
    kernel and adding pf and IPv6 profiles to the APU2 graph gave the best
    n316981 kernel so far: see [Built-in pf and IPv6
    profiles](#built-in-pf-and-ipv6-profiles). Building ipfw in as well
    speeds up ipfw but slows pf down by about as much: see [Built-in
    ipfw](#built-in-ipfw).

## The short version

1. A router runs the same few hundred kernel functions for every packet,
   millions of times per second.
2. The CPU keeps a small, fast copy of recently used code: the **instruction
   cache**. When the code it needs is not in that cache, it waits.
3. Where the linker places each function in memory decides how well those
   functions share the instruction cache. Between BSDRP 2.3 and 2.4, unrelated
   source changes moved functions around, and the hot ones started to push
   each other out of the cache.
4. The fix asks the linker to put the hot functions first, next to each other,
   in a fixed order. The CPU then fetches about half as many cache lines per
   packet, and throughput comes back.

## Background: how the CPU fetches code

### Code is just bytes in memory

When the kernel is compiled, each function becomes a sequence of machine
instructions, a few hundred bytes to a few kilobytes long. The **linker** then
glues all these functions one after the other into a single file, the kernel
image. When the machine boots, that image is loaded into RAM: every function
gets an **address**, the place in memory where its first instruction lives.

To run a function, the CPU reads its instructions from that address.

### RAM is slow, so the CPU keeps a cache

Reading from RAM takes on the order of a hundred CPU cycles. A CPU that
waited that long for every instruction would be very slow, so it keeps small
copies of recently used memory close to itself, in **caches**:

```mermaid
flowchart LR
    CPU(("<b>CPU core</b><br/>executes<br/>instructions"))
    L1(("<b>L1 instruction cache</b><br/>32 KB<br/>a few cycles"))
    L2(("<b>L2 cache</b><br/>1-4 MB<br/>tens of cycles"))
    RAM(("<b>RAM</b><br/>gigabytes<br/>~100+ cycles"))

    CPU ---|"<b>hit</b>: fast"| L1
    L1 ---|"<b>miss</b>: wait"| L2
    L2 ---|"<b>miss</b>: wait longer"| RAM

    classDef router fill:#ffe3e3,stroke:#c92a2a,stroke-width:2px,color:#222
    classDef host fill:#e9ecef,stroke:#6c757d,stroke-width:2px,color:#222
    class CPU router
    class L1,L2,RAM host
```

The figures are orders of magnitude, not exact values for a given CPU. The one
that matters here is the **L1 instruction cache**: on both lab CPUs (Intel Atom
C2758 and AMD GX-412TC) it holds only 32 KB of code.

- If the instruction the CPU needs is in L1, it is a **hit**: no waiting.
- If not, it is a **miss**: the CPU stalls until the code arrives from L2 or
  RAM.

### The cache works in 64-byte lines

The cache does not copy single instructions. It copies fixed blocks of 64
bytes called **cache lines**. Asking for one instruction brings in the 64 bytes
around it.

A 32 KB cache therefore holds 512 lines. Two consequences:

- **Neighbors come for free.** If the next function the CPU needs sits right
  after the current one, it is probably already in the line just loaded.
- **Unused neighbors waste space.** If a hot function sits next to code that
  never runs during packet forwarding (error handling, configuration code),
  part of every line loaded is wasted.

### Each address has only a few possible places in the cache

A cache is not a free-for-all where any line can go anywhere. To be fast,
the hardware computes from the address a small group of slots, called a
**set**, and the line can only be stored in one of the few slots of that set.
When the set is full, the oldest line in it is thrown out (**evicted**).

So two functions whose addresses map to the same set compete for the same few
slots, even when the rest of the cache is empty. If the CPU alternates between
them, each one keeps evicting the other: every access is a miss. These are
called **conflict misses**, and they depend only on *where* the code is placed,
not on how much code there is.

## The problem: a router runs the same code millions of times

### The per-packet path

Forwarding one packet goes through a chain of kernel functions, always the
same ones:

```mermaid
flowchart LR
    NIC(("<b>NIC</b><br/>packet<br/>arrives"))
    RX(("<b>driver RX</b><br/>iflib, igb, ix<br/>cxgbe"))
    ETH(("<b>Ethernet</b><br/>ether_input<br/>ether_demux"))
    IP(("<b>IP</b><br/>ip_input<br/>ip_tryforward"))
    FW(("<b>firewall</b><br/>pf, ipfw<br/>or ipf"))
    RT(("<b>route lookup</b><br/>fib4_lookup"))
    OUT(("<b>output</b><br/>ether_output<br/>arpresolve"))
    TX(("<b>driver TX</b>"))

    NIC --> RX --> ETH --> IP --> FW --> RT --> OUT --> TX

    classDef router fill:#ffe3e3,stroke:#c92a2a,stroke-width:2px,color:#222
    classDef host fill:#e9ecef,stroke:#6c757d,stroke-width:2px,color:#222
    class RX,ETH,IP,FW,RT,OUT,TX router
    class NIC host
```

Add memory allocation (`m_free`, UMA), locks (`__mtx_lock_sleep`), `memcpy`
and interrupt handling, and a few hundred functions are involved. At 10
Gigabit Ethernet line rate, minimum-size packets arrive at 14.88 million per
second. On the 1 GHz AMD CPU of a PC Engines APU2, forwarding one packet
costs about 4000 to 5300 CPU cycles in total, so every cycle saved per packet
counts.

### What changed between BSDRP 2.3 and 2.4

BSDRP 2.4 is built on a newer FreeBSD source tree. Thousands of unrelated
changes (new drivers, new features, bug fixes) were added. None of them
touched the forwarding code in a way that would make it slower, yet the
benchmarks showed ipfw and pf 6 to 16% slower than on 2.3 on an Atom C2758.

The forwarding functions did not change, but **their addresses did**: every
function added or grown elsewhere shifts the functions placed after it. In
the stock kernel the hot functions are spread over several megabytes,
interleaved with code that never runs while forwarding:

```mermaid
flowchart TB
    subgraph STOCK["Stock kernel: hot functions scattered"]
        direction LR
        A1["ip_input<br/>(hot)"] --- B1["cold code<br/>200 KB"] --- A2["ether_output<br/>(hot)"] --- B2["cold code<br/>1.5 MB"] --- A3["ip_tryforward<br/>(hot)"] --- B3["cold code<br/>..."]
    end
    subgraph ORD["Ordered kernel: hot functions packed first"]
        direction LR
        C1["ip_tryforward"] --- C2["ether_output"] --- C3["ip_input"] --- C4["... 116 more<br/>hot functions"] --- C5["all the<br/>cold code"]
    end

    classDef hot fill:#ffe3e3,stroke:#c92a2a,stroke-width:2px,color:#222
    classDef cold fill:#e9ecef,stroke:#6c757d,stroke-width:2px,color:#222
    class A1,A2,A3,C1,C2,C3,C4 hot
    class B1,B2,B3,C5 cold
    style STOCK fill:#f8f9fa,stroke:#495057,color:#222
    style ORD fill:#f8f9fa,stroke:#495057,color:#222
```

In the scattered layout, whether two hot functions collide in the same cache
set is a matter of luck. In 2.3 the luck was good, in 2.4 it was bad. Any
future source change can flip it again.

### How we know it is the cache

Guessing is not enough; the CPU can count what happens inside it. Its
**performance counters** count events such as instructions executed, cycles
spent and instruction cache misses. On FreeBSD, `pmcstat(8)` reads them.

On an APU2 forwarding at line rate, comparing the stock 2.4 kernel with the
ordered kernel (same source code, only the layout differs), per forwarded
packet:

| Measurement (inet4 forwarding) | Stock 2.4 | Ordered | Change |
|:-------------------------------|----------:|--------:|-------:|
| Instructions executed          | 2971      | 2902    | -2%    |
| CPU cycles                     | 5326      | 3984    | -25%   |
| L1 instruction cache misses    | 100.2     | 49.8    | -50%   |

Read it like this:

- The CPU runs **almost the same instructions**: the work is the same.
- It suffers **half the instruction cache misses**: the layout is better.
- So it needs **25% fewer cycles** per packet, which matches the +34%
  throughput measured for this configuration.

Raw data and scripts are in the netbenches repository, see
[Measurements](#measurements).

## The fix: tell the linker where to put the functions

### Step 1: one section per function

By default, the compiler puts all the functions of a source file into one
block called a **section** (named `.text`). The linker can move sections, but
not what is inside them, so functions from the same file always stay
together, in the file's order.

The compiler flag `-ffunction-sections` changes this: every function gets
its own section (`.text.ip_input`, `.text.ether_output`, ...). Now the linker
can place each function independently.

### Step 2: give the linker an order list

The FreeBSD linker, `ld.lld`, accepts `--symbol-ordering-file=<file>`: a text
file with one function name per line. The listed functions are placed first,
in the listed order; everything else follows as usual.

```mermaid
flowchart LR
    SRC(("<b>C sources</b><br/>ip_input.c<br/>if_ethersubr.c"))
    CC(("<b>clang</b><br/>-ffunction-sections"))
    OBJ(("<b>object files</b><br/>one section<br/>per function"))
    LIST(("<b>order list</b><br/>gen-order.txt"))
    LD(("<b>ld.lld</b><br/>--symbol-ordering-file"))
    KERN(("<b>kernel</b><br/>hot functions<br/>packed first"))

    SRC --> CC --> OBJ --> LD --> KERN
    LIST --> LD

    classDef router fill:#ffe3e3,stroke:#c92a2a,stroke-width:2px,color:#222
    classDef host fill:#e9ecef,stroke:#6c757d,stroke-width:2px,color:#222
    class CC,LD router
    class SRC,OBJ,LIST,KERN host
```

The generated machine code of each function is unchanged; only the addresses
move. This is why function ordering carries little functional risk: no
behavior changes, only speed.

The beginning of the list used on the lab machines looks like this:

```
ip_tryforward
ether_output
lock_delay
ip_input
__mtx_lock_sleep
netisr_dispatch_src
ether_nh_input
arpresolve
bsearch4_lookup
m_free
...
```

### Building the order list

The list was not written by hand. It came from **profiles**: recordings, made
with `pmcstat(8)` while the router forwards traffic, of how much CPU time each
function uses.

A list learned on a single machine works well on that machine but includes
its NIC driver and its CPU's quirks. To get one list for all BSDRP users, the
**generic** list (called GEN in the benchmarks) keeps what different routers
have in common:

```mermaid
flowchart TB
    P1(("<b>Atom C2758</b><br/>Chelsio T520<br/>profile"))
    P2(("<b>Atom C2758</b><br/>Intel 82599<br/>profile"))
    P3(("<b>APU2</b><br/>Intel i210<br/>profile"))
    COMMON(("<b>1. common hot functions</b><br/>60, sorted by weight"))
    MEM(("<b>2. memcpy family</b><br/>6"))
    V6(("<b>3. IPv6 path</b><br/>16"))
    IFLIB(("<b>4. iflib shared code</b><br/>no NIC driver"))
    GEN(("<b>gen-order.txt</b><br/>119 functions"))

    P1 --> COMMON
    P2 --> COMMON
    P3 --> COMMON
    COMMON --> GEN
    MEM --> GEN
    V6 --> GEN
    IFLIB --> GEN

    classDef router fill:#ffe3e3,stroke:#c92a2a,stroke-width:2px,color:#222
    classDef host fill:#e9ecef,stroke:#6c757d,stroke-width:2px,color:#222
    class P1,P2,P3 host
    class COMMON,MEM,V6,IFLIB,GEN router
```

1. **Common hot functions**: the 60 functions that are hot on all three
   machines, sorted by their combined share of CPU time. This is the core
   forwarding path: `ip_tryforward`, `ether_output`, `ip_input`, mbuf and UMA
   allocation, locks, route lookup, interrupt entry.
2. **The `memcpy` family** (`memcpy_erms`, `memmove_erms`, ...).
3. **The IPv6 forwarding path** (`ip6_tryforward`, `ip6_input`,
   `nd6_resolve`, `fib6_lookup`, ...). The profiles were IPv4-only, so these
   were added explicitly.
4. **Shared iflib code** hot on both Intel machines (iflib, busdma,
   taskqueue). No function specific to one NIC model is included.

Functions written in assembly cannot be split per function: they move with
their whole source file. The ordered block ends up about 87 KB long.

## Measurements

All benchmarks: 2000 flows of minimum-size UDP packets at line rate, 5 runs
per point with a reboot between each, median value. Seven configurations
(plain forwarding, then ipf, ipfw and pf, each stateless and stateful), in
IPv4 and IPv6: 14 data points per machine. Each line gives the range over
those 14 points.

| Machine and NIC | Kernel | vs stock 2.4 | vs 2.3 |
|:----------------|:-------|:-------------|:-------|
| Atom C2758, Chelsio T520-SO (10G) | ordered | +0.4% to +21.0% | -3.6% to +13.0% |
| Atom C2758, Chelsio T520-SO (10G) | BSDRP image with both enabled by default | +0.2% to +20.8% | -3.6% to +12.8% |
| Atom C2758, Intel 82599 (10G) | ordered, `prefer_mpring=1` | +3.8% to +34.0% | +0.1% to +20.9% |
| Atom C2758, Intel 82599 (10G) | BSDRP image with both enabled by default | +3.6% to +34.2% | -0.1% to +22.2% |
| PC Engines APU2, Intel i210 (1G) | ordered | -4.5% to +33.7% | -34.9% to -9.7% |
| PC Engines APU2, Intel i210 (1G) | ordered, `prefer_mpring=1` | +25.8% to +68.1% | -5.2% to +11.4% |
| PC Engines APU2, Intel i210 (1G) | BSDRP image with both enabled by default | +24.7% to +67.4% | -4.9% to +11.3% |

The same kernel file and the same order list were used on all three machines.

The "ordered" lines used a kernel built by hand and swapped onto a stock 2.4
image. The "BSDRP image" lines flashed the full image produced by the BSDRP
build, with function ordering and `prefer_mpring` enabled by default, as a
user would install it. It was benched on all three machines and performs like
the hand-built kernel. On the APU2 it is within 1% on all 14 points. On the
Chelsio it is within 1.5% on 11 of the 14 points, and 1.8% to 2.9% lower on
the three others, all configurations whose results vary by 2 to 12% from run
to run. On the 82599 it is within 1.3% on 12 of the 14 points; the two other
points, ipf-stateful, are 2.2% and 3.4% lower, a configuration whose results
vary by 3 to 7% from run to run. The same image shows no such drop on the
APU2, so this is most likely run-to-run noise.

The APU2 lines show that 2.4 had a **second, independent** regression on
Intel NICs: iflib, the framework shared by the Intel drivers, switched its
default transmit path. The loader tunable `net.iflib.prefer_mpring="1"`
restores the previous path. Function ordering alone cannot recover that loss,
and the tunable alone cannot recover the layout loss; together they bring the
APU2 back to the 2.3 level. BSDRP sets this tunable in `/boot/loader.conf.local`
from the release after 2.4.

Firewalls with large code, such as pf, gain less than plain forwarding: their
hot code alone is bigger than the 32 KB L1 instruction cache, so a better
layout cannot make it fit.

### Graphs

Each graph compares, configuration by configuration, BSDRP 2.3 (grey), the
stock 2.4 image (red) and the 2.4 image built with function ordering and
`prefer_mpring` (green). The bar is the median of 5 runs; the small black
whisker shows the lowest and highest run.

#### PC Engines APU2, Intel i210 (1G)

![PC Engines APU2, Intel i210 (1G), IPv4: BSDRP 2.3 vs stock 2.4 vs 2.4 image with function ordering](../../assets/images/documentation/technical_docs/function-ordering-apu2-inet4.png)

![PC Engines APU2, Intel i210 (1G), IPv6: BSDRP 2.3 vs stock 2.4 vs 2.4 image with function ordering](../../assets/images/documentation/technical_docs/function-ordering-apu2-inet6.png)

#### Atom C2758, Chelsio T520-SO (10G)

![Atom C2758, Chelsio T520-SO (10G), IPv4: BSDRP 2.3 vs stock 2.4 vs 2.4 image with function ordering](../../assets/images/documentation/technical_docs/function-ordering-chelsio-inet4.png)

![Atom C2758, Chelsio T520-SO (10G), IPv6: BSDRP 2.3 vs stock 2.4 vs 2.4 image with function ordering](../../assets/images/documentation/technical_docs/function-ordering-chelsio-inet6.png)

#### Atom C2758, Intel 82599 (10G)

![Atom C2758, Intel 82599 (10G), IPv4: BSDRP 2.3 vs stock 2.4 vs 2.4 image with function ordering](../../assets/images/documentation/technical_docs/function-ordering-82599-inet4.png)

![Atom C2758, Intel 82599 (10G), IPv6: BSDRP 2.3 vs stock 2.4 vs 2.4 image with function ordering](../../assets/images/documentation/technical_docs/function-ordering-82599-inet6.png)

### Raw results

Full results, graphs, raw data and the scripts used:

- [APU2, ordered kernel, with the per-packet counter measurements and the kernel configuration](https://github.com/ocochard/netbenches/blob/master/AMD_GX-412TC_4Cores/Intel_i210AT/firewalls/results/fbsd16-n316428.BSDRP.2.4.function-ordering/README.md)
- [APU2, ordered kernel with `prefer_mpring`](https://github.com/ocochard/netbenches/blob/master/AMD_GX-412TC_4Cores/Intel_i210AT/firewalls/results/fbsd16-n316428.BSDRP.2.4.function-ordering.prefer_mpring/README.md)
- [APU2, BSDRP image with both enabled by default](https://github.com/ocochard/netbenches/blob/master/AMD_GX-412TC_4Cores/Intel_i210AT/firewalls/results/fbsd16-n316428.BSDRP.2.4-425460b/README.md)
- [Atom C2758 with Chelsio T520-SO, ordered kernel](https://github.com/ocochard/netbenches/blob/master/Atom_C2758_8Cores/Chelsio_T520-SO/firewalls/results/fbsd16-n316428.BSDRP.2.4.generic-ordering/README.md)
- [Atom C2758 with Chelsio T520-SO, BSDRP image with both enabled by default](https://github.com/ocochard/netbenches/blob/master/Atom_C2758_8Cores/Chelsio_T520-SO/firewalls/results/fbsd16-n316428.BSDRP.2.4-425460b/README.md)
- [Atom C2758 with Intel 82599, ordered kernel with `prefer_mpring`](https://github.com/ocochard/netbenches/blob/master/Atom_C2758_8Cores/Intel_82599/firewalls/results/fbsd16-n316428.BSDRP.2.4.generic-ordering.prefer_mpring/README.md)
- [Atom C2758 with Intel 82599, BSDRP image with both enabled by default](https://github.com/ocochard/netbenches/blob/master/Atom_C2758_8Cores/Intel_82599/firewalls/results/fbsd16-n316428.BSDRP.2.4-425460b/README.md)

## A second method: ordering by call graph

### Why the order list broke on a newer FreeBSD

FreeBSD 16-CURRENT n316981 removed mp_ring, the iflib transmit path that
`prefer_mpring` selected, and replaced it with a new one. Three functions of
the order list disappeared, and the new transmit functions were left at their
default link position: `iflib_transmit`, now one of the three hottest
functions on the APU2, sat about 9 MB away from the ordered block.

The obvious fix was to rebuild the list the same way, from new APU2 profiles.
The new list covered more of the hot code (62% of the CPU time instead of
56%), yet the kernel got **slower**: up to 18% on IPv4 against the old list,
ipfw the most.

The reason is in [Each address has only a few possible places in the
cache](#each-address-has-only-a-few-possible-places-in-the-cache). A list
sorted by how much CPU time each function uses packs the hot functions
together, but says nothing about which of them land in the same cache set.
The ordered block is about 88 KB, almost three times the 32 KB cache, so it
wraps around the cache several times. Adding a few functions in the middle
shifts everything after them and reshuffles which functions collide, including
with code whose addresses do not move: the firewall modules and the NIC driver.
The old list was good partly by luck, and the new one lost that luck.

### What the call graph adds

A **call graph** records which function calls which, and how often. The
packet path is a chain: the driver calls `iflib_rxeof`, which calls
`ether_input`, which calls `netisr_dispatch_src`, and so on. If each function
is placed right after the one that calls it, the whole chain is laid out in
the order it runs. A stretch of code laid out end to end cannot collide with
itself in the cache as long as it fits in the cache: the collisions the list
left to luck are avoided by construction.

This idea is old. **Pettis-Hansen** (1990) joins functions along the most
frequent calls first. **C3**, also called hfsort (2017, used at Facebook),
appends each function after its most frequent caller and keeps the groups
small. **CDSort** (cache-directed sort, from Facebook's BOLT optimizer) goes
further and directly scores how often a call or a return has to jump far
away in memory. The FreeBSD linker, `ld.lld`, implements the last two:

```
--call-graph-ordering-file=<file>      # lines of "caller callee weight"
--call-graph-profile-sort=cdsort       # or hfsort
```

With these options the linker computes the order itself; no order list is
given.

```mermaid
flowchart LR
    PROF(("<b>pmcstat</b><br/>profiles"))
    CG(("<b>call graph</b><br/>caller callee weight"))
    LD(("<b>ld.lld</b><br/>cdsort"))
    KERN(("<b>kernel</b><br/>call chains<br/>laid out in order"))

    PROF --> CG --> LD --> KERN

    classDef router fill:#ffe3e3,stroke:#c92a2a,stroke-width:2px,color:#222
    classDef host fill:#e9ecef,stroke:#6c757d,stroke-width:2px,color:#222
    class LD router
    class PROF,CG,KERN host
```

### Building the call graph

The same `pmcstat(8)` profiles provide the call graph: each sample records the
chain of functions active at that moment, from the interrupt down to the
function running. Following hfsort, each sample adds weight to one arc: from
the function that was running to its caller. Weights are normalized per
profile, so every configuration counts the same.

Two details matter:

- **Module frames are skipped.** When the caller is inside `ipfw.ko` or
  `pf.ko`, which the linker never sees, the arc goes to the nearest caller
  that is in the kernel.
- **Weights come from the running function only, not from every function in
  the chain.** Counting every function in the chain would give the most
  weight to functions such as `gtaskqueue_run_locked`, which are always in
  the chain but run once per batch of packets, not once per packet.

On the APU2 the resulting graph has 186 arcs. The heaviest are what one
would expect:

```
iflib_encap_locked iflib_encap 52661
ether_output_frame iflib_transmit 41570
_task_fn_rx iflib_rxeof 34042
ip_input ip_tryforward 29912
ip_tryforward ether_output 25677
```

With cdsort, the receive, IP and transmit chain, including the `igb` driver,
lands within the first 36 KB of the kernel code:

| Function            | Old order list | cdsort  |
|:--------------------|---------------:|--------:|
| `ip_tryforward`     | +0x0           | +0x1ae0 |
| `iflib_rxeof`       | +0x11bd0       | +0x5f30 |
| `iflib_transmit`    | +0x8a9ae0      | +0x2d40 |
| `igb_isc_txd_encap` | +0x2e2c60      | +0x4a40 |

Offsets are from the start of the kernel code.

### Comparison

Layouts of the same FreeBSD n316981 kernel, built from the same source
tree, on the APU2 (same 14 data points as above). The generic call graph is
described in [One call graph for three
machines](#one-call-graph-for-three-machines):

| Layout | vs old order list | vs BSDRP 2.4 + mp_ring | vs 2.3 |
|:-------|:------------------|:-----------------------|:-------|
| Old order list (the n316981 image) | | -27.4% to -11.2% | -24.6% to -1.9% |
| Rebuilt order list | -17.9% to +6.1% | -40.3% to -6.0% | -38.0% to -1.2% |
| cdsort call graph | +1.7% to +17.5% | -17.1% to -1.9% | -18.6% to +3.1% |
| cdsort generic call graph | -13.5% to +12.0% | -26.6% to -3.6% | -28.0% to +7.3% |
| cdsort, pf built in, pf profiles | -23.0% to +22.5% | -34.7% to -0.6% | -35.5% to +10.6% |
| cdsort, pf built in, pf and IPv6 profiles | -2.2% to +24.4% | -16.7% to +4.2% | -12.0% to +16.0% |
| cdsort, pf and ipfw built in, ipfw, pf and IPv6 profiles | +1.7% to +30.9% | -18.0% to +3.0% | -20.4% to +9.1% |

- **cdsort is faster than the old list on all 14 points**, and faster than the
  rebuilt list on 12. The largest gains are on ipfw (+10% to +17%), the
  configuration where the layout luck mattered most.
- **The rebuilt list shows the risk of the first method**: more hot code in
  the list, worse results.
- **Plain forwarding is back to the 2.3 level** with cdsort (+0.9% IPv4,
  +3.1% IPv6).
- **cdsort does not close the whole gap to BSDRP 2.4 with mp_ring.** That
  kernel still uses an order list, and might gain from cdsort too, so the
  remaining 2% to 17% is an upper bound on what the new iflib transmit path
  costs, not a measure of it.

Each graph compares BSDRP 2.3 (grey), the 2.4 image with mp_ring (green), and
three n316981 layouts: old order list (blue), cdsort from the APU2 call graph
(orange) and cdsort from the generic call graph (dark red). The two pf
built-in kernels are compared in [Built-in pf and IPv6
profiles](#built-in-pf-and-ipv6-profiles).

![PC Engines APU2, Intel i210 (1G), IPv4: n316981 kernel layouts vs BSDRP 2.3 and 2.4 with mp_ring](../../assets/images/documentation/technical_docs/function-ordering-cdsort-apu2-inet4.png)

![PC Engines APU2, Intel i210 (1G), IPv6: n316981 kernel layouts vs BSDRP 2.3 and 2.4 with mp_ring](../../assets/images/documentation/technical_docs/function-ordering-cdsort-apu2-inet6.png)

### One call graph for three machines

BSDRP ships one amd64 kernel, so its layout must suit every machine, not only
the APU2. A generic call graph was built from profiles of three machines on
the same n316981 image: the APU2 (Intel i210, `igb` driver), and an 8-core
Atom C2758 with an Intel 82599 (`ix` driver) and with a Chelsio T520 (`cxgbe`
driver). Each machine contributed IPv4 profiles of the 7 configurations plus
IPv6 profiles of forwarding and ipfw, and the six groups (3 machines, 2
address families) were given equal weight. The merged graph has 296 arcs, and
cdsort places the hot path of all three drivers, IPv4 and IPv6 within the
first 56 KB of kernel code.

The kernels from both graphs were then benched on the three machines,
against the old order list of the n316981 image:

| Machine | APU2-only graph | generic graph | APU2-only vs generic |
|:--------|:----------------|:--------------|:---------------------|
| APU2, Intel i210 (1G) | faster on all 14 points, +1.7% to +17.5% | faster on 10 of 14 points, -13.5% to +12.0% | faster on 12 of 14 points, up to +21.6% |
| Atom C2758, Intel 82599 (10G) | -6.6% to +4.6%, 9 of 14 points within 2.2% | faster on 11 of 14 points, -2.1% to +5.9% | slower on 10 of 14 points, down to -10.8% |
| Atom C2758, Chelsio T520 (10G) | -5.8% to +6.1%, 8 of 14 points within 2.2% | faster on 10 of 14 points, -7.9% to +6.1% | slower on 9 of 14 points, down to -8.1% |

- **The 10G machines gain a little**, mostly on IPv6. Their Atom C2758 cores
  also have a 32 KB instruction cache, but each set has 8 slots instead of 2
  on the APU2, so code competing for the same set evicts itself far less.
- **The APU2 loses most of what its own graph gained.** With the APU2-only
  graph, the `igb` receive and transmit path fitted in the first 28 KB. In the
  generic layout, `ix` and `cxgbe` functions sit in between, and the same
  path spreads over 56 KB, more than the 32 KB cache. This is the likely
  cause; it was not measured with cache counters.
- **The APU2-only graph was good on IPv6 without any IPv6 profile.** The IPv6
  path shares most of its functions with IPv4: driver, iflib, Ethernet layer.

- **The APU2-only graph costs the 10G machines little.** In its layout the
  `ix` and `cxgbe` functions are 2.5 to 3.5 MB away from the hot block, yet
  both machines stay close to the old order list. Their largest losses are
  on IPv6: ipfw on the 82599 (-6.6% and -5.5%), pf-stateless and
  ipf-stateful on the T520 (-4.8% and -5.5%).

So one merged graph is not a free improvement: it helps the machines that
need it least and costs the one that needs it most. The APU2-only graph is
the better single layout for BSDRP: it gains up to 21.6% on the APU2 over the
merged graph, and costs the 10G machines up to 8 to 11% against the merged
graph, while staying within about 6% of the old order list. The next
section adds pf and IPv6 profiles of the APU2 to its graph.

### Built-in pf and IPv6 profiles

The firewalls run as kernel modules (`pf.ko`, `ipfw.ko`, `ipl.ko`), outside
the kernel link, so the call graph cannot place any of their functions. pf
can be built into the kernel instead (`device pf` in the kernel
configuration). This does not filter anything by itself: pf hooks into the
packet path only once it is enabled (`pfctl -e`, or `pf_enable` in
`rc.conf`), so the forwarding, ipf and ipfw tests run with pf idle. ipfw
needs more care, see [Built-in ipfw](#built-in-ipfw).

Two kernels were built, both with pf built in. pf profiles were taken on a
first pf built-in kernel and added to the APU2 graph:

1. **pf profiles, no IPv6 profile.** Slower than the APU2-only graph on 12 of
   14 points, and slower on every IPv6 point, by 5.8% to 30.2%. Forwarding
   over IPv6 falls from 944 Kpps to 699 Kpps. With no IPv6 profile, the
   IPv6 functions are placed outside the hot block, and in this layout they
   land where they compete with it for the same cache slots. The APU2-only
   graph had no IPv6 profile either, and was lucky.
2. **pf and IPv6 profiles** (the two APU2 IPv6 profiles of forwarding and
   ipfw added). Faster than the first one on all 14 points, by up to 45.8%,
   and `ip6_tryforward` moves from 9 MB away into the first 80 KB.

Results of the second kernel:

- **The best n316981 kernel on the APU2 so far.** Faster than the old order
  list on 13 of 14 points (+1.0% to +24.4%, ipf-stateless IPv4 -2.2%).
- **Not a strict improvement over the APU2-only graph.** Faster on 8 of 14
  points, by up to 14.9% (forwarding IPv4) and 14.5% (pf-stateless IPv6),
  slower on 6, by up to 9.4% (ipf-stateless IPv4).
- **Forwarding is above BSDRP 2.4 with mp_ring** for the first time on
  n316981: +4.2% IPv4, +2.3% IPv6. Every firewall test is still 4.0% to
  16.7% below it.
- **pf built in and pf in the graph change together**, so these data do not
  separate the two. pf-stateful gains 5.4% (IPv4) and 9.7% (IPv6) over the
  APU2-only graph, where pf was a module.

The lesson for building the call graph: profile every path that runs on the
router, including IPv6, rather than counting on unlisted functions being
placed harmlessly. On the APU2's 2-way cache a single layout change moved
data points by up to 46%.

Each graph compares BSDRP 2.3 (grey), the 2.4 image with mp_ring (green),
the old order list (blue), the APU2-only cdsort graph (orange), and the two
pf built-in kernels: pf profiles (dark red) and pf and IPv6 profiles
(purple).

![PC Engines APU2, Intel i210 (1G), IPv4: n316981 kernels with and without pf built in vs BSDRP 2.3 and 2.4 with mp_ring](../../assets/images/documentation/technical_docs/function-ordering-cdsort-pf-apu2-inet4.png)

![PC Engines APU2, Intel i210 (1G), IPv6: n316981 kernels with and without pf built in vs BSDRP 2.3 and 2.4 with mp_ring](../../assets/images/documentation/technical_docs/function-ordering-cdsort-pf-apu2-inet6.png)

### Built-in ipfw

Unlike pf, a built-in ipfw is active from boot, and its default rule denies
all traffic: a router with ipfw built in and no rules loaded forwards
nothing. Two settings make it behave like pf, idle until configured:

- `options IPFIREWALL_DEFAULT_TO_ACCEPT` in the kernel configuration, so a
  boot without rules does not cut traffic;
- `net.inet.ip.fw.enable="0"` and `net.inet6.ip6.fw.enable="0"` in
  `/boot/loader.conf`, so that ipfw does not hook into the packet path.

`firewall_enable="YES"` in `rc.conf` then turns it on as usual: the ipfw
startup script finds it built in, does not load `ipfw.ko`, and sets both
values back to 1. The bench recorded the state before each test: ipfw on in
the ipfw tests, off with no hook in all the others.

ipfw profiles were taken on a first kernel with ipfw built in, and replaced
the `ipfw.ko` ones in the pf and IPv6 graph. Against the pf and IPv6 kernel:

- **ipfw is faster on all 4 points**, by 1.2% to 9.7%, and 18.5% to 30.9%
  faster than with the old order list. ipfw-stateful (+3.0%) and
  ipfw-stateless (+0.6%) over IPv6 reach BSDRP 2.4 with mp_ring, the first
  n316981 firewall tests to do so.
- **pf is slower on all 4 points**, by 4.9% to 14.6%, and forwarding by 6.0%
  (IPv4) and 4.0% (IPv6), although ipfw is off in those tests: only the
  layout changed for them.
- **Over the 14 points the mean change is -1.0%.** `ipfw_chk` alone is 18 KB;
  with it in the hot block, the code of both firewalls and both address
  families no longer fits the APU2's 32 KB, 2-way instruction cache, and
  gains in one test are paid in another. This is the likely cause; it was not
  measured with cache counters.

Both kernels beat the old order list (on 13 and 14 points). Which one suits
BSDRP better depends on whether its users run pf or ipfw more; the benchmarks
cannot decide that.

Each graph compares BSDRP 2.3 (grey), the 2.4 image with mp_ring (green),
the old order list (blue), the APU2-only cdsort graph (orange), the pf and
IPv6 kernel (purple) and the kernel with ipfw built in too (dark red).

![PC Engines APU2, Intel i210 (1G), IPv4: n316981 kernels with pf and ipfw built in vs BSDRP 2.3 and 2.4 with mp_ring](../../assets/images/documentation/technical_docs/function-ordering-cdsort-ipfw-apu2-inet4.png)

![PC Engines APU2, Intel i210 (1G), IPv6: n316981 kernels with pf and ipfw built in vs BSDRP 2.3 and 2.4 with mp_ring](../../assets/images/documentation/technical_docs/function-ordering-cdsort-ipfw-apu2-inet6.png)

Full results, profiles and scripts:

- [APU2, n316981 image (old order list), with the APU2 profiles](https://github.com/ocochard/netbenches/blob/master/AMD_GX-412TC_4Cores/Intel_i210AT/firewalls/results/fbsd16-n316981.BSDRP/README.md)
- [APU2, n316981 with the rebuilt order list](https://github.com/ocochard/netbenches/blob/master/AMD_GX-412TC_4Cores/Intel_i210AT/firewalls/results/fbsd16-n316981.BSDRP.hotness-reorder/README.md)
- [APU2, n316981 with the cdsort call-graph order](https://github.com/ocochard/netbenches/blob/master/AMD_GX-412TC_4Cores/Intel_i210AT/firewalls/results/fbsd16-n316981.BSDRP.cdsort/README.md)
- [APU2, n316981 with the generic cdsort call graph, with the merged graph and the script](https://github.com/ocochard/netbenches/blob/master/AMD_GX-412TC_4Cores/Intel_i210AT/firewalls/results/fbsd16-n316981.BSDRP.cdsort-generic/README.md)
- [APU2, n316981 with pf built in and pf profiles, with the pf profiles](https://github.com/ocochard/netbenches/blob/master/AMD_GX-412TC_4Cores/Intel_i210AT/firewalls/results/fbsd16-n316981.BSDRP.cdsort-pf/README.md)
- [APU2, n316981 with pf built in, pf and IPv6 profiles](https://github.com/ocochard/netbenches/blob/master/AMD_GX-412TC_4Cores/Intel_i210AT/firewalls/results/fbsd16-n316981.BSDRP.cdsort-pf-inet6/README.md)
- [APU2, n316981 with pf and ipfw built in, ipfw, pf and IPv6 profiles, with the ipfw profiles](https://github.com/ocochard/netbenches/blob/master/AMD_GX-412TC_4Cores/Intel_i210AT/firewalls/results/fbsd16-n316981.BSDRP.cdsort-ipfw/README.md)
- [Intel 82599, n316981 image, with profiles](https://github.com/ocochard/netbenches/blob/master/Atom_C2758_8Cores/Intel_82599/firewalls/results/fbsd16-n316981.BSDRP/README.md), [with the generic cdsort call graph](https://github.com/ocochard/netbenches/blob/master/Atom_C2758_8Cores/Intel_82599/firewalls/results/fbsd16-n316981.BSDRP.cdsort-generic/README.md) and [with the APU2 cdsort call graph](https://github.com/ocochard/netbenches/blob/master/Atom_C2758_8Cores/Intel_82599/firewalls/results/fbsd16-n316981.BSDRP.cdsort/README.md)
- [Chelsio T520, n316981 image, with profiles](https://github.com/ocochard/netbenches/blob/master/Atom_C2758_8Cores/Chelsio_T520-SO/firewalls/results/fbsd16-n316981.BSDRP/README.md), [with the generic cdsort call graph](https://github.com/ocochard/netbenches/blob/master/Atom_C2758_8Cores/Chelsio_T520-SO/firewalls/results/fbsd16-n316981.BSDRP.cdsort-generic/README.md) and [with the APU2 cdsort call graph](https://github.com/ocochard/netbenches/blob/master/Atom_C2758_8Cores/Chelsio_T520-SO/firewalls/results/fbsd16-n316981.BSDRP.cdsort/README.md)

## How BSDRP enables it

The order list ships in the BSDRP sources as `BSDRP/kernels/amd64.function-order`.
The build copies it next to the kernel configuration as `function-order.txt`,
and the amd64 kernel configuration adds two lines:

```
makeoptions	CONF_CFLAGS=-ffunction-sections
makeoptions	LDFLAGS=--symbol-ordering-file=${S}/amd64/conf/function-order.txt
```

- `CONF_CFLAGS=-ffunction-sections` is [step 1](#step-1-one-section-per-function).
- `LDFLAGS=--symbol-ordering-file=...` is [step 2](#step-2-give-the-linker-an-order-list).
  `${S}` is the kernel build's variable for the `sys/` directory of the
  source tree, so the path stays valid wherever the tree is built.

See [Customizing the kernel](../technical-docs.md#customizing-the-kernel)
for where the kernel configuration lives in the BSDRP build. The list used
in the benchmarks and its source profiles are in the
[netbenches repository](https://github.com/ocochard/netbenches/tree/master/AMD_GX-412TC_4Cores/Intel_i210AT/firewalls/results/fbsd16-n316428.BSDRP.2.4.function-ordering/kernel).

To check that the ordering was applied on a running router, the first
functions of the list should have neighboring addresses:

```
nm -n /boot/kernel/kernel | grep -E ' (ip_tryforward|ether_output|ip_input)$'
```

!!! warning "Rebuilding in an existing build tree"
    Changing `CONF_CFLAGS` does not make an incremental kernel build
    recompile anything: the old object files, without one section per
    function, are only relinked. The linker can then move only whole source
    files, and the ordering is much coarser. Delete the kernel object
    directory (or run `make clean-jail`) before the first build with this
    option. A fresh build is not affected.

## Limits

- **The list is tied to a source version.** If a function is renamed or
  removed in a later FreeBSD source tree, it silently drops out of the order,
  and the gain fades. The list must be checked, and possibly rebuilt from new
  profiles, when the source tree is updated. FreeBSD n316981 is an example:
  see [Why the order list broke on a newer
  FreeBSD](#why-the-order-list-broke-on-a-newer-freebsd). A call graph has
  the same dependency, but the linker recomputes the whole layout from it.
- **Kernel modules are not ordered.** `pf.ko`, `ipfw.ko` and `ipl.ko` are
  separate files loaded at run time; only the main kernel is ordered. pf and
  ipfw can be built in instead, see [Built-in pf and IPv6
  profiles](#built-in-pf-and-ipv6-profiles) and [Built-in
  ipfw](#built-in-ipfw).
- **The instruction cache is a budget.** On the APU2, adding one firewall's
  hot code to the ordered block slowed the other: no single layout is best
  for every configuration.
- **amd64 only.** The profiles come from amd64 machines; other architectures
  would need their own.
- **It is tuned for forwarding.** The list favors the packet path. A machine
  doing something else (a file server, for example) would not benefit, and
  could in theory lose a little.

## Glossary

| Term | Meaning |
|:-----|:--------|
| Address | The position of a byte in memory. Each function starts at an address. |
| Cache line | The 64-byte block the cache copies from memory in one go. |
| Call graph | The list of which function calls which, and how often. |
| Conflict miss | A miss caused by two pieces of code whose addresses compete for the same cache set, while other parts of the cache may be free. |
| Evict | Throw a line out of the cache to make room for another. |
| Hit / miss | Whether the code the CPU asks for is already in the cache (hit) or must be fetched from slower memory (miss). |
| Hot / cold code | Code that runs for every packet / code that rarely or never runs during forwarding. |
| L1 instruction cache | The smallest and fastest cache, holding only code. 32 KB on the lab CPUs. |
| Linker | The tool (`ld.lld` on FreeBSD) that assembles compiled functions into one executable file and decides their addresses. |
| Mpps | Million packets per second, the unit of router throughput. |
| Performance counter | A hardware counter inside the CPU that counts events such as cycles, instructions or cache misses. Read on FreeBSD with `pmcstat(8)`. |
| Profile | A record of where the CPU spends its time, function by function. |
| Section | A named block of an object file that the linker places as a whole. |
| Set | The small group of cache slots in which a given address may be stored. |
