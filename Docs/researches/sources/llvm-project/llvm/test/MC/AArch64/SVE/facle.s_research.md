# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/facle.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/facle.s`
Positive test for `facle`; disassembly canonicalizes same-width forms to `facge` with reversed operands. Its main value is alias-policy regression coverage for absolute floating less-or-equal compares.
