# Research: sources/llvm-project/llvm/test/MC/AArch64/dot-req.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/dot-req.s`
Purpose: positive `.req` coverage across GPR, scalar FP, vector, and alias-to-alias usage. Key symbols are `fred`, `bob`, `ada`, and typed aliases like `b6/h5/s4/d3/q2/v1`; integration is operand substitution before instruction matching, with risk in width/type preservation after rebinding.
