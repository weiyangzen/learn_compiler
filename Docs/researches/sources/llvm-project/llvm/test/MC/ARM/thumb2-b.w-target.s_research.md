# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-b.w-target.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-b.w-target.s`
Purpose: checks `b.w` target expressions involving labels, forward references, and a `0x1000000` additive term. Important symbols are `start`, `1`, and `2`, and the test asserts final resolved immediates in disassembly. Risk: expression folding around local labels and current-location arithmetic is easy to regress.
