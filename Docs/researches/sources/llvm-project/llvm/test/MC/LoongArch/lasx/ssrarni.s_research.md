# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/ssrarni.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/ssrarni.s`
Purpose: verifies immediate saturating rounded narrowing arithmetic-right-shift instructions `xvssrarni.*` and unsigned-result variants. Role: protects one of the most suffix-heavy immediate families in LASX. Study note: this is exactly the sort of decoder table likely to regress without explicit coverage.
