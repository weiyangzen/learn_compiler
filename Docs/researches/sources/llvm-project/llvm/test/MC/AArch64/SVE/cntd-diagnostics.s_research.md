# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cntd-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntd-diagnostics.s`
Negative coverage for `cntd`, mirroring `cntb-diagnostics.s` but for doubleword granularity. It mainly protects operand-class validation for result registers, `mul` immediates, and legal pattern tokens.
