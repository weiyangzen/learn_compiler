# Research: sources/llvm-project/llvm/test/MC/ARM/basic-arm-instructions-v8.1a.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/basic-arm-instructions-v8.1a.s`
Purpose: mixed positive/negative coverage for Armv8.1-A A32/Thumb additions, mainly `vqrdmlah/vqrdmlsh` and `setpan`. Important config: both ARM and Thumb runs, negative `v8` baseline runs, and explicit invalid-type/lane tests before valid `s16/s32` forms; integration role: feature gating plus operand-shape validation for v8.1A extensions; risk/study note: `setpan` also tests non-predicability in Thumb IT blocks.
