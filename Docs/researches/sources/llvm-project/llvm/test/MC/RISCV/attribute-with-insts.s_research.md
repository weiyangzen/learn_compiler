# Research: sources/llvm-project/llvm/test/MC/RISCV/attribute-with-insts.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/attribute-with-insts.s`
Purpose: verifies `.attribute arch` alone can enable instruction assembly without `-mattr` or `.option` directives. Important configuration is `.attribute arch, "rv64i2p1_m2p0_a2p1_f2p2_d2p2_c2p0"`; instructions then cover atomic, compressed, FP fused multiply-add, integer, and RV64 `addw`. Integration role: confirms attribute-driven feature enabling feeds the assembler proper. Risk/study note: this also shows the file’s declared arch can exceed the command-line triple’s baseline capability assumptions.
