# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx90a_err_pos.s

Source group: `group-006885-5ae6e486b7f7`
Grouped report: `Docs/researches/groups/group-006885-5ae6e486b7f7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx90a_err_pos.s`
- Purpose: position-sensitive diagnostic test for two GFX90A operand hazards.
- Important configuration: `not llvm-mc -triple=amdgcn -mcpu=gfx90a ... | FileCheck %s --strict-whitespace`.
- Important symbols/cases: even-alignment enforcement on `ds_gws_init a1 ...` and overlap detection on `v_mfma_f64_16x16x4f64` where source 2 partially overlaps destination.
- Dependencies: AGPR/VGPR register validation, MFMA overlap checker, exact diagnostic/caret emission from `llvm-mc`.
- Integration role: pins two subtle correctness checks that matter for matrix instructions and DS GWS operand encoding.
- Risks: tiny file with very exact caret checks, so any wording or formatting drift breaks it; only representative overlap/alignment cases are covered.
- Study notes: this file highlights two classes of backend invariants worth remembering when reading AMDGPU MC tests: register alignment and register-range overlap are first-class semantic checks.
