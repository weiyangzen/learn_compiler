# Research: sources/llvm-project/llvm/test/MC/AArch64/mapping-within-section.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/mapping-within-section.s`
Purpose: verifies mapping-symbol transitions inside a single section as code and data directives interleave. Important items are `.ascii/.byte/.hword/.word/.xword/.single/.double/.space/.zero/.fill/.org` and explicit global `$d`; integration is in-section code/data classification, with risk around `.org` and user-defined `$d/$x` symbols.
