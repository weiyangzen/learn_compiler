# Research: sources/llvm-project/llvm/test/MC/ARM/error-location-post-layout.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/error-location-post-layout.s`
Purpose: checks late expression-evaluation errors report the right source locations and messages after layout. Important symbols are `.set v1, -undef`, common symbol `common`, subtraction `a-undef`, and `.equ STACK_START, (a + undef)`; integration is assignment/expression evaluation diagnostics in the post-layout phase; risk is dependency on exact line/column formatting.
