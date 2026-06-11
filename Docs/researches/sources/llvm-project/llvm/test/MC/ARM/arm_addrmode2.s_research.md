# Research: sources/llvm-project/llvm/test/MC/ARM/arm_addrmode2.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm_addrmode2.s`
Purpose: focused encoding test for Addressing Mode 2 post-indexed and pre-indexed forms used by word/byte transfer instructions. Important symbols/config: `ldrt/ldrbt/strt/strbt`, register-offset with shifts, and implicit `[r0]` canonicalized to post-index `#0`; integration role: isolates a single ARM addressing-mode encoder/printer path; study note: good reference for how post-index syntax is normalized in output.
