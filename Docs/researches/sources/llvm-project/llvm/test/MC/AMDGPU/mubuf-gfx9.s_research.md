# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mubuf-gfx9.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mubuf-gfx9.s`
Purpose: verifies gfx9-only D16 and D16-hi MUBUF instructions, plus explicit rejection on older VI hardware. Important symbols/configuration: dual `GFX9` and `VI-ERR` prefixes ensure the same source both encodes on `gfx900` and diagnoses “instruction not supported” on `tonga`. Dependencies/integration: exercises subtarget feature gating for opcodes like `buffer_load_*_d16`, `buffer_load_format_d16_hi_x`, and `buffer_store_format_d16_hi_x`. Risks/study notes: useful for studying how LLVM distinguishes “legal syntax, illegal subtarget” from parse failures; also shows `tfe` tuple sizing on D16 loads.
