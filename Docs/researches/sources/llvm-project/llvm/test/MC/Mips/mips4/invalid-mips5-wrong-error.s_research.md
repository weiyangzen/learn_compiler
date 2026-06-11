# Research: sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips5-wrong-error.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips5-wrong-error.s`
Documents that many paired-single `.ps` and related instructions currently fail as `unknown instruction` on `mips4`. The list is large: arithmetic, compare, move, and fused operations across the `.ps` family. This is technical-debt tracking rather than correctness; once support or better diagnostics arrive, many expectations here will need coordinated revision.
