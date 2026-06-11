# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvkned.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvkned.s`
- Purpose: validates AES vector crypto (`Zvkned`) scheduling on P800.
- Important symbols/config: comment restricts to `e32`; exercises round, mix, decrypt, key-schedule, and zero-round ops: `vaesef/em/dm`, `vaeskf1/2.vi`, `vaesz.vs`; checks all opcode spellings and LMUL scaling from `mf2` to `m8`.
- Dependencies/integration: depends on `vsetvli` state being modeled and all ops sharing `SiFiveP800VectorArith`.
- Risks/study notes: only performance/legal-shape coverage, not semantic AES correctness; useful as a compact inventory of all `Zvkned` mnemonics the backend claims to model uniformly.
