# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_ds_err.s

Source group: `group-006887-718ff2702680`
Grouped report: `Docs/researches/groups/group-006887-718ff2702680_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_ds_err.s`
- Purpose: negative coverage for GWS-only DS syntax on `gfx900`.
- Important symbols/configuration: every case uses `nogds` with `ds_gws_*` instructions and expects explicit “`nogds` is not allowed” diagnostics, with and without max offsets.
- Dependencies/integration: checks semantic validation of DS instruction modifiers rather than encoding.
- Risks/study notes: small file but important because it locks down modifier policy for a special instruction subset; diagnostic wording/column changes will break it.
