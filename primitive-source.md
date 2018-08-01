# Primitive: Source
The source is a component that produces packets.

- [Description](#description)
- [Syntax](#syntax)
- [Semantics](#semantics)
- [Data propagation](#data-propagation)
- [Invariants](#invariants)
- [Block equations](#block-equations)
- [Idle equation](#idle-equations)

## Description
The source is a component with a single output channel `o`. Furthermore it has one parameter `msg`, stating which types of packets can be produced by the source. We assume sources to be fair to all the possible types it can produce. This means that a source always eventually produces packets of each possible type. 

## Syntax

Here is an example declaring a source primitive producing packets of type `token_t`:

```
chan src_out := Source(token_t)[SRC];
```

## Semantics
The outgoing channel `o` of a source is `irdy` if and only if the source trying the send a packet. The data on `o` is equal to the packet the source is trying to send.

## Data propagation
The possible packet types on the outgoing channel `o` of a source is equal to the `msg` parameter of this source.
```
𝞽(o) = msg
```

## Invariants
The total number of packets on the outgoing channel `o` of a source is equal to the sum of the number of packets that of type `msg` on this channel.
```
#o = ∑{#o(d) | d ∈ msg}
```

## Block equations
Since a sink has no incoming channels, it also doesn't have block equations.

## Idle equations
As we assume live sources, the output of a source idle for a colorset `C` if and only if `C ∩ msg = ∅`.
```
idle(o, C) = C ∩ msg == ∅
```