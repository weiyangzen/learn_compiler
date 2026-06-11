# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-straddles-region.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-straddles-region.s`
- Purpose: confirms a region-local LMUL instrument does not affect instructions outside the region.
- Important symbols/config: region `foo` contains one instrumented `vadd`; a trailing `vadd` exists outside but is excluded from checked region stats.
- Dependencies/integration: region filtering plus instrumentation scoping.
- Risks/study notes: important for tooling isolation; a state leak past `LLVM-MCA-END` would be hard to notice elsewhere.
