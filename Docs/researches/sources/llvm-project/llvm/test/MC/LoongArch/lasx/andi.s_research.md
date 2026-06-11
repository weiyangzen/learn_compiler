# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/andi.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/andi.s`
Purpose: checks encoding and round-trip printing for `xvandi.b` with an 8-bit immediate. Role: protects immediate parsing and encoding for byte-wise vector AND-immediate. Risk/study note: only one lane form is sampled, so range/variant coverage is intentionally narrow.
