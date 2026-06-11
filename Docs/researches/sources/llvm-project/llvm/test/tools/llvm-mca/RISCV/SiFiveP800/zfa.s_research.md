# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/zfa.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/zfa.s`
- Purpose: scalar floating-point extension (`Zfa`) scheduling test for SiFiveP800.
- Important symbols/config: covers `fli.{h,s,d}` immediate-load forms and `fround{,nx}.{h,s,d}`; checks that `fli` maps to integer/mul resources while `fround*` map to `SiFiveP800FloatArith`.
- Dependencies/integration: depends on full instruction tables and resource-name stability; unlike RVV tests, this exercises scalar FP and integer issue queues together.
- Risks/study notes: the interesting modeling choice is that `fli` is treated like integer-immediate generation, not FP arithmetic; that is likely intentional and worth preserving.
