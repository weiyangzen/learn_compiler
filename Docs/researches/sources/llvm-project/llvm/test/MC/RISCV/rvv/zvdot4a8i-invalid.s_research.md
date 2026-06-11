# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvdot4a8i-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvdot4a8i-invalid.s`
Purpose: Negative mask-overlap tests for `Zvdot4a8i`.
Important symbols/configuration: Uses `+experimental-zvdot4a8i`; checks `vdot4a.vv` and `.vx` with `vd=v0` under `v0.t`.
Dependencies/integration: Confirms the assembler rejects destination overlap with the mask register, not just source overlap.
Risks/study notes: Good reference for a different class of vector hazard: mask aliasing rather than widening group conflicts.
