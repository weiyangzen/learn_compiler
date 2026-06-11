# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avxvnni.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avxvnni.s`
Purpose: tests VEX-encoded VNNI (`{vex}` prefix) for XMM/YMM `vpdp*` instructions without AVX-512 masking. Important expected model mirrors AVX-512VL compute cost: reg forms `1 uOp / 5 cyc / 1.00 RT`, XMM memory forms `2 uOps / 11 cyc`, YMM memory forms `2 uOps / 12 cyc`. Dependencies are llvm-mca’s instruction tables and exact printer output for the `{vex}` prefix. Study note: this file is useful for comparing VEX VNNI against EVEX VL VNNI; visible differences are mostly syntactic rather than scheduler-related.
