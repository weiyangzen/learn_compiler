# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-bmi2.s

Source group: `group-007113-2412f07475f2`
Grouped report: `Docs/researches/groups/group-007113-2412f07475f2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-bmi2.s`

- Purpose: Haswell instruction-table regression set for BMI2 instructions: `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, and `shrx`.
- Important structure/config: each opcode is tested in 32-bit and 64-bit forms, with paired register and memory-source variants; checks cover instruction info and full per-port pressure.
- Visible model facts: `mulx` is the notable complex case, modeled as 4 uOps for `mulxl` and 3 for `mulxq`, both latency 4, throughput 1.0; `pdep`/`pext` are 1-uOp, latency-3 instructions; rotate/variable-shift families are lightweight 1-uOp register ops, with memory forms adding a load uOp.
- Dependencies/integration: complements the separate `mulx-same-regs.s` regression by covering the ordinary BMI2 performance model; relies on Haswell port tables and canonicalized printed mnemonics such as `mulxl`, `pdepq`, `rorxq`.
- Risks/study notes: the 32-bit and 64-bit `mulx` forms differ materially in resource distribution, so this file is important for catching width-specific model regressions; as with other `llvm-mca` tests, it checks timing/resource metadata rather than architectural results.
