# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-diagnostics.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-diagnostics.s`
Purpose: large negative test suite for Thumb2 parser and matcher diagnostics: malformed IT blocks, coprocessor immediate ranges, branch ranges, `movw/movt` operand rules, invalid `pc`/`sp` usage, ARM-only instructions, and more. Important configuration is dual `thumbv7`/`thumbv8` runs to compare near-miss messages. Study note: this file is diagnostic-contract heavy, so even benign matcher reordering can break it.
