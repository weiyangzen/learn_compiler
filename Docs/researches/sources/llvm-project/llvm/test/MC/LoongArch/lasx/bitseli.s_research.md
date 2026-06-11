# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/bitseli.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/bitseli.s`
Purpose: positive check for `xvbitseli.b`, the immediate bit-select form. Important symbols are the byte immediate and fixed encoding bytes. Role: protects an immediate logical-permute style instruction distinct from the register-based `xvbitsel.v`. Study note: range validation is delegated to the shared invalid-immediate file.
