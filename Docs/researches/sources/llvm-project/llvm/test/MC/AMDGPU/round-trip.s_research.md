# Research: sources/llvm-project/llvm/test/MC/AMDGPU/round-trip.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/round-trip.s`
Purpose: ensures AMDGPU assembly is stable after one canonicalization pass through `llvm-mc`. Important symbols/configuration: the test preserves comments, rewrites source twice, and diffs the two generated files; the single `s_nop 0` covers a prior end-of-statement/newline bug. Dependencies/integration: this is an assembler pretty-print/idempotence check, not an encoding test. Risks/study notes: extremely small but valuable for printer/parser round-trip stability.
