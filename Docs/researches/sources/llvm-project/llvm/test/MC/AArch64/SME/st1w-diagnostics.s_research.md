# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/st1w-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1w-diagnostics.s`
Negative parser/semantic coverage for SME `st1w`. Legal matrix forms are `za[0-3]{h|v}.s`; the selector register must be `w12-w15`, the selector offset is `[0,3]`, predicates are restricted to plain `p0-p7`, and indexed memory must use `lsl #2`. Integration role is width-specific regression protection for 32-bit tile store operand rules.
