# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips4-wrong-error.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips4-wrong-error.s`
- Purpose/coverage: minimal wrong-error test for `bc2tl` and `bc2fl` under `-mcpu=mips32r6`, again asserting rejection currently appears as `unknown instruction`.
- Notes: Smaller than the MIPS32 wrong-error file and focused on the MIPS IV subset. Risk is that a future fix to feature diagnostics will require coordinated updates across both wrong-error tests.
