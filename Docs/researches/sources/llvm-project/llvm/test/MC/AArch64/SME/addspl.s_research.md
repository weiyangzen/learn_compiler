# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/addspl.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addspl.s`
Positive encoding smoke test for `addspl` with zero, negative, maximum positive, and minimum negative immediates, including `sp` as both source and destination. The exact byte encodings document how signed scaled immediates are packed. Integration role is MC coverage for a scalar SME address helper; risk is sign/offset encoding bugs.
