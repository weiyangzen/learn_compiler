# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips32-wrong-error.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips32-wrong-error.s`
Documents wrong current diagnostics for `bc2*` forms with and without explicit condition-code operands on `mips32r6`. Its only dependency is the `llvm-mc` stderr path and `FileCheck` line matching, but it is useful because it locks down parser behavior across operand spellings. Risk is that this is intentionally validating a bug, not correctness.
