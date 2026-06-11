# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/andv.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/andv.s`
Positive reduction test for `andv` across `.b/.h/.s/.d`, accepted with `+sve` or `+sme`. It is concise but important because reduction instructions cross vector and scalar register classes and often regress in printers or operand validation.
