# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-lea.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-lea.s`
Purpose: exhaustive LEA matrix covering width (`w/l/q`), base/index/address-size combinations, scale 1/2, and displacements `0`, `-16`, `1024`. Important result is total uniformity: every listed form is `1 uOp / 1 cyc / 0.50 RT` with equal SBPort0/SBPort1 pressure and no memory effects, confirming LEA is treated strictly as address-generation arithmetic. Integration role: regression-tests assembler normalization (`lea 0()` becoming `leaq 0, %rcx`, redundant scale-1 normalization, mixed 32/64-bit addressing) and scheduler invariance across addressing forms. Risk/study note: because the file intentionally assumes no complexity penalty for “complex” addresses, any future AGU-sensitive modeling change would cause very broad failures.
