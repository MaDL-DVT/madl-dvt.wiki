# Primitive: Patient source
The patient source is a component that produces packets. Its behavior is identical to a regular [source](primitive-source). However, when producing a liveness proof for a network all packets produced by patient sources are ignored. That is, a network is deemed live if and only if all packets produced by regular sources do not get stuck in the network.

## Syntax

Here is an example of a patient source producing packets of type `token_t`:

```
chan psrc_out := PatientSource(token_t)[PSRC];
```

## More information

For more information on the source primitive we refer to the following sections:
- [Description](primitive-source#description)
- [Semantics](primitive-source#semantics)
- [Data propagation](primitive-source#data-propagation)
- [Invariants](primitive-source#invariants)
- [Block equations](primitive-source#block-equations)
- [Idle equation](primitive-source#idle-equations)