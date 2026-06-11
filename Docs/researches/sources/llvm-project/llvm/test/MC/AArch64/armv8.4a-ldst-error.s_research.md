# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-ldst-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-ldst-error.s`
Negative test for RCpc-immediate load/store forms introduced with Armv8.4-A. It stresses invalid destination/base registers and offset bounds for `STLUR*`, `LDAPUR*`, `LDAPURSB/H/SH/SW`, asserting both operand-kind errors and the signed range `[-256, 255]`. Integration role is parser/diagnostic validation; risk is that many checks hardcode exact wording and caret placement.
