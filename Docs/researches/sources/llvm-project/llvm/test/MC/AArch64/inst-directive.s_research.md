# Research: sources/llvm-project/llvm/test/MC/AArch64/inst-directive.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/inst-directive.s`
Purpose: ensures `.inst` in an object section creates code bytes and a `$x` mapping symbol, not `$d`. Important symbols are section `.inst.aarch64_inst` and function `aarch64_inst`; integration is mapping-symbol emission for raw instruction directives.
