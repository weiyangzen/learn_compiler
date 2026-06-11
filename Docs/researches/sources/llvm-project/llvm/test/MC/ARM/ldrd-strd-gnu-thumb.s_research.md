# Research: sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-thumb.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-thumb.s`
Purpose: positive Thumb-mode coverage for GNU `ldrd/strd` aliases, including the Thumb-only allowance for odd `Rt`. Important symbols are writeback/post-index/offset forms using `r10`, plus `r1,r2` pair cases. Integration role is Thumb alias lowering and encoding; study note: this contrasts with ARM rules where odd `Rt` is not allowed.
