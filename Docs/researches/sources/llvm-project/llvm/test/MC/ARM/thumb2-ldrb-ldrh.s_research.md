# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrb-ldrh.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrb-ldrh.s`
Purpose: negative test for Thumb2 byte/halfword loads to `pc`, which are reserved for preload hints or otherwise invalid. Coverage spans `ldrb`, `ldrsb`, `ldrh`, and `ldrsh`, with immediate, negative, and `pc`-relative addressing. Study note: diagnostics are intentionally loose here; the file just checks that assembly fails.
