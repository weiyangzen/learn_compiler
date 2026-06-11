# Research: sources/llvm-project/llvm/test/MC/AMDGPU/out-of-range-registers.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/out-of-range-registers.s`
Purpose: validates register-range, register-alignment, and subtarget-availability diagnostics across scalar, vector, special, and tuple registers. Important symbols/configuration: many prefixes (`SICIVI9-ERR`, `GFX10-ERR`, `GFX1250-ERR`, etc.) show that the same textual register may be legal, illegal, or map to renamed instructions depending on generation. Dependencies/integration: covers parser register-class validation and instruction-selection effects, e.g. `s_add_i32` becoming `s_add_co_i32` on GFX1250. Risks/study notes: especially useful for edge behavior around `s104+`, `ttmp12+`, `flat_scratch_*`, `tba/tma`, tuple alignment, and high VGPR tuple validation on newer GPUs.
