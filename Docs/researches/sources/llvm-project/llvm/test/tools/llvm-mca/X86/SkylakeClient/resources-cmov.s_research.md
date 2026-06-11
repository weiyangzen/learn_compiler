# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-cmov.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-cmov.s`
This is exhaustive CMOV coverage for 16 condition codes across 16/32/64-bit destinations and register vs memory sources. Important content is the pattern that most CMOVs are 1 uOp/1-cycle for register inputs, while `cmovbe*` and `cmova*` are modeled as 2 uOps/2 cycles; memory forms add load cost and sometimes a third uOp. Integration role is to pin down condition-specific scheduling differences, not just generic “cmov” behavior. Risk/study note: the file is large but structurally repetitive, so a backend change that affects one condition family can trigger many lines; it is useful for spotting unexpected asymmetry between logically related predicates.
