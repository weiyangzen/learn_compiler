# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvkned.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvkned.s`
Purpose: P670 version of the AES `Zvkned` scheduling test.

Important symbols/config: same `e32`-only instruction set as the P400 file, but expected totals and some `vaesz.vs` throughputs differ slightly at larger LMUL (`1/2/4` instead of always matching sibling ops). Resource pressure is on `SiFiveP600VEXQ0`.

Dependencies/integration: exercises P600 scheduler specialization for AES vector ops while reusing the same ISA coverage pattern. It verifies that backend scheduling differences across cores are encoded and stable.

Risks/study notes: this file is more sensitive than the P400 one because not all instructions remain perfectly uniform at larger LMUL. `vaesz.vs` appears cheaper than the others at some LMULs, which is an important model distinction to preserve.
