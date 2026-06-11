# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/fma3-read-after-ld-2.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/fma3-read-after-ld-2.s`
Purpose: same FMA dependency regression, but the first `vaddps` writes `%xmm2`, the destination of the following FMA. The checked results intentionally match file 1, so this asserts that destination overlap does not create a distinct hazard in current models. Risk: operand-read/write semantics for FMA encodings are easy to regress.
