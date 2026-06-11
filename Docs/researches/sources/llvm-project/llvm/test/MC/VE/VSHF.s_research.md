# Research: sources/llvm-project/llvm/test/MC/VE/VSHF.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VSHF.s`
Vector shuffle `vshf` with two vector inputs and scalar/immediate shuffle control. Role is important because operand ordering is nontrivial and `%vix` is supported. Risk is field-order regressions.
