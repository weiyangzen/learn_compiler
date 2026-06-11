# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/trn2.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/trn2.s`
Positive encode/decode regression for `trn2` over both `z` and `p` register classes and all supported widths. Role and dependencies match `trn1.s`; together they bracket the pair of transpose variants and make alias/byte drift easy to detect.
