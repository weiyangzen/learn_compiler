# Research: sources/llvm-project/llvm/test/MC/ARM/neon-mul-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-mul-encoding.s`
Purpose: tests base NEON multiply operations, saturating high multiplies, polynomial multiply, widening multiply, doubling long multiply, and scalar-by-lane multiply forms, including 2-operand aliases. Important symbols/config: `vmul`, `vqdmulh`, `vqrdmulh`, `vmull`, `vqdmull`, and many lane-implied destination forms are checked against exact bytes and normalized printing. Dependencies/integration: exercises both parser aliasing and backend encoding logic for vector-vector and vector-scalar-lane forms across `d` and `q` registers. Risks/study notes: this file is especially valuable for alias behavior because many source lines omit the explicit destination operand; it does not test rejected lane ranges or unsupported element kinds.
