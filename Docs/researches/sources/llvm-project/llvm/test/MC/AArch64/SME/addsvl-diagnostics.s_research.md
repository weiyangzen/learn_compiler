# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/addsvl-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addsvl-diagnostics.s`
Negative sibling of `addspl-diagnostics.s`, but for `addsvl`. It enforces the same `[-32,31]` immediate range and forbids a register third operand. Integration role is immediate parsing for the vector-length-scaled helper form.
