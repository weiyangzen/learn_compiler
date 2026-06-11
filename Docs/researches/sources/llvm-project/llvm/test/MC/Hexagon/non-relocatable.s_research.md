# Research: sources/llvm-project/llvm/test/MC/Hexagon/non-relocatable.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/non-relocatable.s`
Negative test asserting that a symbolic operand is rejected for an instruction form that cannot carry relocation. The single example `rol(r5:4,#r2)` is intentionally malformed; it integrates as relocation-eligibility validation. Risk is sparse context, so the file is mainly a guardrail.
