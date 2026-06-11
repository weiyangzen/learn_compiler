# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_dpp16.s

Source group: `group-006807-2d071a2f4db9`
Grouped report: `Docs/researches/groups/group-006807-2d071a2f4db9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_dpp16.s`
Purpose: the DPP16 companion to the previous file, but for `+real-true16`. It validates true16 register-lane syntax together with DPP16 encoding and gfx1200 rejection.

Important symbols/configuration: same dual-`RUN` structure as the fake16 version, but with `-mattr=+real-true16`. The file uses `.l/.h` operands throughout DPP16 cases, e.g. `v5.l`, `v1.h`, `v2.l`, alongside DPP controls and modifiers like `bitop3`, `clamp`, `mul`, and `op_sel`.

Dependencies: same DPP16/MC/FileCheck feature stack, plus parser support for combining true16 lane syntax with DPP16 forms.

Integration role: verifies that true16 spelling composes correctly with DPP16 encodings and feature gating. It closes the syntax matrix: base VOP3 vs DPP16, fake16 vs real-true16.

Risks: this is another large mirror file, so mismatches between the real-true16 and fake16 test surfaces can hide parser regressions if only one side is updated. Like the fake16 DPP16 file, it is sensitive to exact diagnostic text for gfx1200 failures.

Study notes: compare directly with `gfx1250_asm_vop3_dpp16-fake16.s`. The key learning is how explicit `.l/.h` spelling replaces fake16’s more implicit half-selection while DPP16 fields stay structurally the same.
