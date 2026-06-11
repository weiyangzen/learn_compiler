# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphi.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphi.s`
Positive encoding/disassembly test for `cmphi`, with same-width vector compares, narrow-vs-`.d` source forms, and immediates `#0` and `#127`. Its integration role is to guard unsigned compare-high encodings and canonical asm text across assembler/disassembler paths under SVE/SME feature flags.
