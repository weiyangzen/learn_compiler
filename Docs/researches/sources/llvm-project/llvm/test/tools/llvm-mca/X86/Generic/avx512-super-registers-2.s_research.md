# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/avx512-super-registers-2.s

Source group: `group-007103-25230170eb34`
Grouped report: `Docs/researches/groups/group-007103-25230170eb34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/avx512-super-registers-2.s`
- Purpose: same super-register dependency test pattern, but with the intermediate redefining instruction writing `%ymm2` and the later consumer using `%zmm2`.
- Important configuration: generic `x86-64` target, two-iteration timeline, steady-state checks over `100` iterations.
- Key symbols/data: the first `vmulps` defines `%zmm2`, `vaddps %ymm1,%ymm1,%ymm2` partially redefines it, and a later `vmulps %zmm2,...` must depend on that write rather than the older full-width definition.
- Dependencies/integration: exercises the same scoreboard/register alias machinery as file 1, but in the opposite width direction.
- Risks/study notes: useful for studying whether `llvm-mca` models upper-lane state conservatively. Identical totals to file 1 imply the dependency engine treats these overlap cases consistently.
