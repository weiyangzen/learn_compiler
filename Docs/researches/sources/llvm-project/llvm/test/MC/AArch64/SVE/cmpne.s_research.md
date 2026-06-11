# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpne.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpne.s`
Positive MC test for `cmpne`, covering same-width vector compares, narrow-vs-`.d`, and signed immediate forms. Integration-wise it protects not-equal compare encoding tables and the disassembler’s willingness to print the same mnemonic rather than an alias.
