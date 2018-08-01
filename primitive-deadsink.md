# Primitive: Dead sink
The dead sink is a component that in theory is capable of consuming packets. However, it is never ready to do so.

- [Description](#description)
- [Syntax](#syntax)
- [Semantics](#semantics)
- [Data propagation](#data-propagation)
- [Invariants](#invariants)
- [Block equations](#block-equations)
- [Idle equation](#idle-equations)

## Description
The dead sink is a component with a single input channel `i`. Dead sinks are never ready to accept a packet.

## Syntax

Here is an example of the declaration of a dead sink named `DSNK` and never consuming packets from channel `in`:
```
chan dsnk_out := DeadSink(in)[DSNK];
```

## Semantics
The incoming channel `i` of a sink is never `trdy`.
```
i.trdy = false
```

## Data propagation
Since a dead sink has no outgoing channels, no data propagation is performed for this primitive.

## Invariants
This primitive has no invariants.

## Block equations
As dead sinks are never ready to consume a packet, the input of a dead sink is always blocked.
```
block(i, C) = true
```

## Idle equations
Since a sink has no outgoing channels, it also doesn't have idle equations.