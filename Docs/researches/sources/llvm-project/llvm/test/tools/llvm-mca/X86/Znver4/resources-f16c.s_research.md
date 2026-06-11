# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-f16c.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-f16c.s`
Purpose: Znver4 test for F16C conversion instructions `vcvtph2ps` and `vcvtps2ph`, including register, load, and store-destination forms. Important expectations: `vcvtph2ps` is 1 uOp for `xmm` dest and 2 uOps for `ymm` dest when sourcing from a register, while memory-source `ymm` is still 1 listed uOp but higher latency; `vcvtps2ph` store forms add store pressure and extra uOps. Integration role: validates mixed-width conversion scheduling, including store-result instructions that are structurally different from pure register ops. Study note: this file is useful for understanding how `llvm-mca` reports memory-destination ops with `MayStore` rather than just treating them as normal vector ALU instructions.
