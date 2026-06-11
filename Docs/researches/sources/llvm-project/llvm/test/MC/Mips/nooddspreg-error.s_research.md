# Research: sources/llvm-project/llvm/test/MC/Mips/nooddspreg-error.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/nooddspreg-error.s`
- Purpose/coverage: ensures `.module nooddspreg` triggers operand-level errors when odd FPU registers are used (`add.s $f1, $f2, $f5`).
- Notes: This is a direct semantic restriction test, not just metadata emission. It checks two source locations on one line, so it is sensitive to exact diagnostic placement.
