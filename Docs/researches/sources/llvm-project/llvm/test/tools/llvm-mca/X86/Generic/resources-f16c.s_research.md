# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-f16c.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-f16c.s`
Purpose: covers F16C conversion ops `vcvtph2ps` and `vcvtps2ph` for XMM/YMM plus register/memory destinations. Important distinctions: `vcvtph2ps` is `2 uOps / 3 cyc / 1.00 RT` in-register, while `vcvtps2ph` is heavier (`3 uOps / 10 cyc / 1.00 RT`) and store-destination forms become `4 uOps / 13 cyc / MayStore`. Integration role: preserves both load/store annotations and asymmetric port pressure between half-to-float and float-to-half directions. Risk: exact output depends on operand order and destination kind, so it doubles as an assembler-printer regression.
