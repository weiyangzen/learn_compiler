# Research: sources/llvm-project/llvm/test/MC/AArch64/error-location-post-layout.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/error-location-post-layout.s`
Purpose: tests post-layout expression-evaluation diagnostics for `.set`. Key failures are unresolved unary negation, illegal use of common symbols, and undefined subtraction operands; integration is late symbol evaluation, with risk in preserving original line/column after deferred resolution.
