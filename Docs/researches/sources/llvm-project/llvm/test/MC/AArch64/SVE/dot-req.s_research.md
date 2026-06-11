# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/dot-req.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dot-req.s`
Positive `.req` coverage showing untyped SVE register aliases like `pbar .req p1` and `zbar .req z1` are valid and can later be used with typed suffixes at instruction sites. It protects the split between alias definition syntax and later element-type qualification.
