# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/dot.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/dot.s`
Purpose: positive encoding/disassembly test for FP8 dot-product instructions. Important forms are vector `fdot` producing half or single precision accumulators and indexed-lane variants; checks also ensure the two feature bits gate the correct subsets (`fp8dot2` vs `fp8dot4`). Dependencies/integration: `llvm-mc`, `llvm-objdump`, feature toggling. Risks/study notes: separate the half-accumulator and single-accumulator forms; they belong to different feature names.
