# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips2-wrong-error.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips2-wrong-error.s`
Tiny wrong-diagnostic regression for `bc2tl` and `bc2fl` under `mips32r6`. It exists to pin that these are rejected as `unknown instruction` today, even if a more precise feature error would be preferable. The risk is minimal but deliberate: once diagnostics improve, this file should change or disappear.
