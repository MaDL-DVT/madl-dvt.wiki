# Primitive: Control Join
The control join is a synchronization primitive.

- [Description](#description)
- [Syntax](#syntax)
- [Semantics](#semantics)
- [Data propagation](#data-propagation)
- [Invariants](#invariants)
- [Block equations](#block-equations)
- [Idle equation](#idle-equations)
- [Tool support](#tool-support)

## Description
The control join is a component with a `n` input channels `[i_1..i_n]` , and a single output channel `o`. Once an incoming packet is ready on all input channels, all these packets are consumed, and the packet from `i_1` is transferred to the output channel.

## Syntax

Example:
```
chan cjn_out := CtrlJoin(in1,in2)[CJN];
```

## Semantics
The semantics of the control join are as follows:
```
i_j.trdy = AND { i_j'.irdy | 1≤j'≤n, j'≠j } && o.trdy, for all 1≤j≤n
o.irdy = AND { i_j.irdy | 1≤j≤n }, for all 1≤j≤n
o.data = i_1.data
```

## Data propagation
The possible datatypes on the outgoing channel of the control join are equal to the possible datatypes on the first incoming channel of the control join.
```
τ(o) = τ(i_1)
```

## Invariants
The number of transfers on each incoming channel of the control join is equal to the number of transfers of the outgoing channel of the control join.
```
#o = Σ_d #i_j(d), for all 1≤j≤n

#o(d) = #i_1(d), for all d∈τ(i_1)
```

## Block equations
The control join is blocked if at least one of its incoming channels is idle, or if its outgoing channel is blocked.
```
block(i_1, C) = OR { idle(i_j, τ(i_j)) | 2≤j≤n } || block(o, C)
block(i_j, C) = OR { idle(i_j', τ(i_j')) | 1≤j'≤n, j'≠j } || ( i_1.irdy && block(o, i_1.data) ), for all 2≤j≤n
```

## Idle equations
The control join has the following idle equations:
```
idle(o, C) = OR { idle(i_j, τ(i_j)) | 2≤j≤n } || idle(i_1, C)
```

## Tool support
In theory the control join primitive has an arbitrary positive number of inputs. However, the (mostly used) basic version of the control join has exactly two inputs. The number of intputs supported by our software differs. 

Below follows an overview of the number of inputs supported by different parts of the code, and (as a result of that) the number of inputs supported for each tool.

| Tool         | Nr of inputs  |
| :----------- | :-----------: |
| dlockdetect  | 2             |
| invs         | 2             |
| m2madl       | 2             |
| m2verilog    | 2             |
| parse        | 2             |

| Source code                     | Nr of inputs  |
| :------------------------------ | :-----------: |
| Madl.Invariants                 | at least 1    |
| Madl.Islands                    | at least 0    |
| Madl.Network - dataPropagation  | at least 1    |
| Madl.Network - validNetwork     | 2             |
| Madl.Deadlock.DeadlockDetection | at least 1    |
| Madl.Deadlock.Nuxmv             | at least 0    |
| Parser.ASTTranslator            | at least 0    |
| Parser.MadlParser               | 2             |
| MaDL2Verilog.VerilogConstants   | at least 0    |
