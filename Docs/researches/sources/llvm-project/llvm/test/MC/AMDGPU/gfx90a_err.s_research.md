# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx90a_err.s

Source group: `group-006885-5ae6e486b7f7`
Grouped report: `Docs/researches/groups/group-006885-5ae6e486b7f7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx90a_err.s`
- Purpose: negative GFX90A test covering instructions still unsupported on `gfx90a`, illegal modifiers/operands, alignment rules, and DPP limitations.
- Important configuration: `not llvm-mc -triple=amdgcn -mcpu=gfx90a`; `FileCheck` prefix `GFX90A`.
- Important symbols/cases: unsupported `ds_*_src2_*`, interpolation/image/exp instructions, illegal `gds`, `lds_direct`, invalid mixed VGPR/AGPR forms, even-alignment requirements for some `ds_gws_*` operands, DPP restrictions for DP ALU, and the same packed-dot `op_sel` prohibitions seen in GFX908.
- Dependencies: AMDGPU parser, feature predicates for GFX90A, AGPR/VGPR operand classification, DPP validator, and image/export opcode support tables.
- Integration role: complements `gfx90a_asm_features.s` by asserting the negative boundary of GFX90A support rather than the new positive surface area.
- Risks: wide scope means failures may come from many validator layers; repeated packed-dot blocks duplicate policy already exercised in GFX908 and increase maintenance cost.
- Study notes: despite the name, GFX90A is not “accept everything newer”; the file is a map of remaining exclusions and hardware-mode constraints.
