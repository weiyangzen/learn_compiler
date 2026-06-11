# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_operands.s

Source group: `group-006768-65ed762be8ae`
Grouped report: `Docs/researches/groups/group-006768-65ed762be8ae_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_operands.s`
- Purpose: cross-generation operand-availability test contrasting GFX10 acceptance with GFX11 rejection for legacy special source operands.
- Important symbols/configuration: three `RUN:` lines check GFX10 encodings, GFX11 assembly text, and GFX11 diagnostics. The file explicitly documents the policy change: `EXECZ`, `VCCZ`, inline constants tied to them, `LDS_DIRECT`, and `POPS_EXITING_WAVE_ID` are no longer legal as SALU/VALU sources on GFX11+, though branch conditions still use `EXECZ`/`VCCZ`.
- Coverage: `s_add_i32`, `v_add_f64`, `v_readfirstlane_b32`, `v_mov_b32`, and `v_add_co_u32` are used with both plain aliases (`execz`, `vccz`, `lds_direct`, `pops_exiting_wave_id`) and canonical `src_*` spellings.
- Dependencies/integration role: validates assembler register tables, aliasing, and GPU-generation gating in the AMDGPU MC layer.
- Risks: mixes positive and negative expectations in one file, so a parser or aliasing regression can cascade across many checks; error text is part of the contract.
- Study notes: the file is useful for mapping “architecturally still exists” versus “legal as generic source operand”; `s_cbranch_execz` and `s_cbranch_vccz` are the explicit exceptions.
