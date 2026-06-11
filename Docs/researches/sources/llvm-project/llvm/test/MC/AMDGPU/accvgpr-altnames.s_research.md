# Research: sources/llvm-project/llvm/test/MC/AMDGPU/accvgpr-altnames.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/accvgpr-altnames.s`
Purpose: checks alternate ACCVGPR register naming (`acc*` accepted, `a*` printed) on gfx908.
Important symbols/configuration: `v_accvgpr_read_b32`, `v_accvgpr_write_b32`, `v_mfma_f32_32x32x1f32`.
Dependencies/integration: assembler register alias parsing and canonical printer naming for MFMA/ACCVGPR instructions.
Risks/study notes: useful reminder that printed canonical names may differ from accepted source aliases.
