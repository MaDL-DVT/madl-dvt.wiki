# Primitive: Sink
The sink is a component that consumes packets.

- [Description](#description)
- [Syntax](#syntax)
- [Semantics](#semantics)
- [Data propagation](#data-propagation)
- [Invariants](#invariants)
- [Block equations](#block-equations)
- [Idle equation](#idle-equations)

## Description
The sink is a component with a single input channel `i`. We assume that sinks are live, meaning a source will *not* always be ready to consume a packet, but it will always *eventually* be ready to consume a packet. Furthermore, a sink does *not* have a selection policy for the types of packets it consumes. Every sink is capable of consuming *all* types of packets.

## Syntax

Here is an example of sink named `SNK` and consuming packets from channel `in`:
```
Sink(in)[SNK];
```

## Semantics
The incoming channel `i` of a sink is `trdy` if and only if the sink is ready to consume a packet.

## Data propagation
Since a sink has no outgoing channels, no data propagation is performed for this primitive.

## Invariants
This primitive has no invariants.

## Block equations
As we assume live sinks without a selection policy, the input of a sink is never blocked.
```
block(i, C) = false
```

## Idle equations
Since a sink has no outgoing channels, it also doesn't have idle equations.