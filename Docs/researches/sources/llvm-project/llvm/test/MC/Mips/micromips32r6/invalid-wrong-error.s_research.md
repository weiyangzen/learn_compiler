# Research: sources/llvm-project/llvm/test/MC/Mips/micromips32r6/invalid-wrong-error.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips32r6/invalid-wrong-error.s`
- Purpose: records misleading-but-current diagnostics for rejected microMIPS32r6 cases.
- Important symbols/config: includes trap forms with third immediates, `syscall 1024`, COP2 loads/stores, `ll/sc` out-of-range offsets, and unaligned `lwl/lwr/swl/swr`, all expected to fail with “instruction requires a CPU feature not currently enabled”.
- Integration/risk/study notes: like the baseline wrong-error file, it documents matcher selection behavior rather than ideal UX.
