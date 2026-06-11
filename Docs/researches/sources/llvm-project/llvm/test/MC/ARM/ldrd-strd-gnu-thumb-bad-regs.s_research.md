# Research: sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-thumb-bad-regs.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-thumb-bad-regs.s`
Purpose: negative Thumb-mode coverage for invalid GNU alias register selections using `r12`. Important symbols are `ldrd r12, [r0, #512]` and `strd r12, [r0, #512]`. Integration role is Thumb alias legality, complementary to ARM bad-reg tests.
