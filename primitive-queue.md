# Primitive: Queue
The queue is a primitive that stores packets.

- [Description](#description)
- [Syntax](#syntax)
- [Semantics](#semantics)
- [Data propagation](#data-propagation)
- [Invariants](#invariants)
- [Block equations](#block-equations)
- [Idle equation](#idle-equations)

## Description
The queue is a component with a single input channel `i`, and a single output channel `o`. As parameter it has a capacity `cap` of type Integer, which must be at least 1. Every incoming packet is stored in the queue. Stored packets are transferred to the output channel using FIFO behavior. The maximum amount of packets that can be stored in the queue is `cap`. We use `size` to denote the current amount of packets stored in the queue, and `size(d)` to denote the current amount of packets of type `d` stored in the queue. Furthermore we use `head` to denote the type of the packet on the head of the queue (i.e. the packet that entered the queue first).

## Syntax

Here is an example of the declaration of a queue named `Q0` with capacity 2 and reading from channels `in`:

```
chan q0_out := Queue(2,in)[Q0];
```

## Semantics
The semantics of the queue are as follows:
```
i.trdy = size < cap
o.irdy = size > 0
o.data = head
```

## Data propagation
The possible datatypes on the outgoing channel of the queue are equal to the possible datatypes on the incoming channel of the queue.
```
τ(o) = τ(i)
```

## Invariants
The number of transfers of a certain color `d` on the outgoing channel of the queue is equal to the number of transfers of `d` on the incoming channel of the queue and the number of packets of type `d` stored in the queue. 
```
#o(d) = #i(d) + size(d), for all d∈τ(o)
```

## Block equations
The queue is blocked if it is full and its outgoing channel is blocked.
```
block(i, D) = block(o, head) && size == cap
```

## Idle equations
The queue is idle if it is empty and its incoming channel is empty, or if a packet with a different type is blocking the head of the queue.
```
idle(o, D) = size == 0 && idle(i, D)
          || size > 0 && head ∉ D && block(o, head) 
```