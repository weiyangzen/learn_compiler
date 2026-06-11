# Research: sources/llvm-project/llvm/test/MC/ARM/negative-immediates-thumb1-fail.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/negative-immediates-thumb1-fail.s`
Purpose: negative Thumb1/Cortex-M0 coverage for wrapped negative immediates that exceed Thumb1 immediate forms or need Thumb2-only instructions. Dependencies/integration: it is purely diagnostic and important for ensuring the NegativeImmediates feature does not overreach on small Thumb targets; the key risk area is preserving the exact mix of “invalid operand,” “range,” and “requires thumb2” notes.
