# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_ds_err.s

Source group: `group-006757-85f0c48b31df`
Grouped report: `Docs/researches/groups/group-006757-85f0c48b31df_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_ds_err.s`
- Purpose: negative MC test for GFX10 DS/GWS instructions, proving the assembler rejects the `nogds` modifier on `ds_gws_*` forms.
- Important symbols/config: `llvm-mc -triple=amdgcn -mcpu=gfx1010`, both `-mattr=+wavefrontsize32` and `+wavefrontsize64`; `FileCheck --implicit-check-not=error:`; instructions covered are `ds_gws_barrier`, `ds_gws_init`, `ds_gws_sema_br`, `ds_gws_sema_p`, `ds_gws_sema_release_all`, `ds_gws_sema_v`.
- Dependencies: LLVM MC parser/AMDGPU backend, FileCheck line-relative diagnostics, DS instruction operand validation.
- Integration role: locks down a specific operand-rule invariant for GFX10 so parser or matcher changes do not silently start accepting an invalid modifier.
- Risks: checks depend on exact diagnostic columns (`:[[@LINE-1]]:...`), so harmless syntax formatting changes can break the test; coverage is narrow and only asserts `nogds` rejection, not adjacent modifier legality.
- Study notes: each case intentionally keeps the base instruction otherwise valid, including `offset:` variants, so the failure isolates the `nogds` token.
