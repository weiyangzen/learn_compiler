# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips5-wrong-error.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips5-wrong-error.s`
Known-wrong diagnostic coverage for MIPS V-ish instructions on `mips32r6`, including `bc1any2*`, `bc1any4*`, and coprocessor-2 memory forms with out-of-range offsets. The notable detail is diagnostic precedence: these checks expect feature errors at a fixed column instead of range/operand errors. Risk is brittleness, since both message text and column numbers are locked down.
