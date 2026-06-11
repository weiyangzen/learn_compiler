# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-2velem.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-2velem.s`
Purpose: large encoding suite for NEON “two vectors and an element” instructions. Key coverage includes integer multiply-accumulate, widening/saturating families, and FP/fullfp16 forms with lane indices and `*2` upper-half variants; integration is lane encoding and feature gating (`+neon,+fullfp16`), with risk around element index bit placement.
