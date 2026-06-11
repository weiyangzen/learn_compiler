# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-avx2.s

Source group: `group-007113-2412f07475f2`
Grouped report: `Docs/researches/groups/group-007113-2412f07475f2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-avx2.s`

- Purpose: companion instruction-table sweep for Haswell AVX2 additions, especially integer-vector operations, broadcasts, permutes, gathers, mask-moves, and variable-lane shifts.
- Important structure/config: same `llvm-mca -instruction-tables` setup as AVX1, but focused on AVX2-only or AVX2-extended encodings such as `vgather*`, `vpgather*`, `vpbroadcast*`, `vpermd`, `vpermps`, `vpsllvd`, `vpsravd`, and `vpsrlvq`.
- Visible model patterns: ordinary register-register integer ops are mostly 1 uOp; memory forms add load pressure; gathers are the standout complex cases with very high uOp counts, multi-port pressure, and poor throughput relative to simple vector ops.
- Dependencies/integration: validates Haswell’s AVX2 scheduler model, gather-specific expansion logic, and canonical mnemonic/resource printing through `FileCheck`.
- Risks/study notes: gather and mask-move modeling is especially sensitive because the expected pressure spans ports 0/1/2/3/5/6; this file is valuable for catching regressions in complex memory-vector instructions, but like the AVX1 file it is purely a performance-model oracle.
