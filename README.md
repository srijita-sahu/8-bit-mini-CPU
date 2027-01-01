# 8-bit-mini-CPU# 8-bit-mini-CPU

An 8-bit accumulator-based mini CPU design with a datapath block diagram, a 10-instruction ISA table, and a sample program ending in `HLT`.

## Datapath Architecture

```text
[Program Counter (PC)]
          |
          v
[Instruction Register (IR)]
          |
          v
    [Data Memory]
          |
          v
        [ALU] <---- [Accumulator]
          |                ^
          +----------------+
