# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported_dpp.s

Source group: `group-006803-c1bcabf6bbeb`
Grouped report: `Docs/researches/groups/group-006803-c1bcabf6bbeb_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported_dpp.s`
Purpose: negative test for instructions whose DPP variants specifically must not assemble on GFX11.

Important symbols/configuration: wave32 and wave64 both run; every case uses a `_dpp` form and expects `error: dpp variant of this instruction is not supported`. Examples include arithmetic (`v_add_co_u32_dpp`, `v_sub_co_u32_dpp`), fake16 shifts/min/max, and f64 conversion/rounding instructions.

Dependencies/integration role: narrower than the general unsupported file; it verifies variant-level gating, not whole-mnemonic rejection. That matters when the base opcode may still exist in another encoding form.

Risks: if the assembler canonicalizes `_dpp` into a base opcode too early, this file will catch loss of variant-specific diagnostics. It also documents that support is orthogonal to wave mode here.

Study notes: compare with `gfx11_unsupported.s` and the e32/e64/sdwa files: LLVM keeps separate rejection paths for unsupported encoding families.
