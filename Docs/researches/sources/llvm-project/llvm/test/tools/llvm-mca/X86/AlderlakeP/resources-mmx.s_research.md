# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-mmx.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-mmx.s`
- Purpose/integration: broad MMX instruction-table regression covering state-management (`emms`), moves, packs, arithmetic, logical ops, shifts, compares, multiply, unpack, and memory/store forms; the file captures a wide spread from zero-side-effect moves to side-effecting `emms` and MMX stores marked `U`.
- Risks/study notes: MMX is legacy and easy to neglect, so this file mainly guards schedule coverage and correct side-effect/store annotations rather than modern performance tuning; interesting outliers are `emms` with 10 uOps/`U`, store forms like `movd %mm0,(%rax)` marked side-effecting, and pack/unpack ops that heavily prefer `ADLPPort05`.
