# Research: sources/llvm-project/llvm/test/MC/Mips/micromips/invalid-wrong-error.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips/invalid-wrong-error.s`
- Purpose: documents known misleading diagnostics for rejected microMIPS instructions.
- Important symbols/config: `sdbbp` and `syscall` cases show the matcher prefers one operand form and reports `expected 10-bit unsigned immediate` or “CPU feature not currently enabled” even when the user may have intended another encoding.
- Integration/risk/study notes: this is a “known diagnostic quality” regression file, not correctness of acceptance; helpful when changing matcher priority.
