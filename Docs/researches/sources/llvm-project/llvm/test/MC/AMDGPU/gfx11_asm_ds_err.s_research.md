# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_ds_err.s

Source group: `group-006764-d896ef9cbf57`
Grouped report: `Docs/researches/groups/group-006764-d896ef9cbf57_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_ds_err.s`
- Purpose: targeted negative tests for DS GWS instructions when `nogds` is used illegally.
- Configuration: negative `llvm-mc` run on `-mcpu=gfx1100 -filetype=null`, with exact error column checks.
- Important symbols: `ds_gws_barrier`, `ds_gws_init`, `ds_gws_sema_br`, `ds_gws_sema_p`, `ds_gws_sema_release_all`, `ds_gws_sema_v`; all paired with `nogds`.
- Dependencies/integration: validates operand/modifier policy in the parser rather than encoding.
- Risks covered: accidental acceptance of `nogds` on instructions that require GDS semantics, and degraded diagnostic positioning.
- Study notes: this complements `gfx11_asm_ds.s`; together they define both the legal and illegal modifier surface for GWS-related DS opcodes.
