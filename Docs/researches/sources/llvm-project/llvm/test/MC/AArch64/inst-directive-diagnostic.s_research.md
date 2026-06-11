# Research: sources/llvm-project/llvm/test/MC/AArch64/inst-directive-diagnostic.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/inst-directive-diagnostic.s`
Purpose: negative parsing tests for `.inst`. It checks missing expressions, trailing commas, symbol operands, and multiple expressions; integration is the directive parser, with risk that malformed `.inst` cascades into generic statement errors.
