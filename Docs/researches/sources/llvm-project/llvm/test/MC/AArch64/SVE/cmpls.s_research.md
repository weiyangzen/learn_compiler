# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpls.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpls.s`
Positive MC test for `cmpls`; same-width vector/vector inputs disassemble as `cmphs` with reversed operands, while other forms preserve `cmpls`. This guards alias canonicalization, opcode selection, and feature gating in one place.
