# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshl-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshl-diagnostics.s`
Rich negative test for `sqshl`, covering immediate-range validation for immediate forms, destructive destination/source identity for both register and immediate forms, width matching, and restricted merging predicates. This file is useful because it shows both operand-shifted and immediate-shifted encodings sharing the same mnemonic family.
