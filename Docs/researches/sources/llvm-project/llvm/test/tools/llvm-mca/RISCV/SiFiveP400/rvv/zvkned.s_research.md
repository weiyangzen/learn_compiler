# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvkned.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvkned.s`
Purpose: tests P470 scheduling for `Zvkned` AES vector instructions, constrained to `e32` as noted in comments.

Important symbols/config: covers `vaesef/em/dm`, both `.vv` and `.vs`, key schedule forms `vaeskf1/2.vi`, and `vaesz.vs`. Assertions show uniform 2-cycle latency and throughput scaling from `1.00` to `8.00` with LMUL.

Dependencies/integration: depends on vector crypto ISA decode and P400 scheduler entries. The comment “These instructions only support e32” is important visible specification, and the test enforces it by omission of other SEWs.

Risks/study notes: all instructions share the same modeled class here, so the test is good at catching gross scheduling regressions but not fine-grained per-op differences. It is also useful for confirming `.vs` forms are scheduled identically to `.vv` on this core.
