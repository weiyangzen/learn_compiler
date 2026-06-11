# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p_dpp8.s

Source group: `group-006792-819124932f22`
Grouped report: `Docs/researches/groups/group-006792-819124932f22_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p_dpp8.s`
Purpose: positive coverage for VOP3P instructions using DPP8 lane selection on GFX11.

Important symbols/configuration: like the DPP16 file, it runs for both wave32 and wave64. It checks `_e64_dpp` encodings with `dpp8:[...]` selectors and `fi`, alongside regular VOP3P modifiers (`neg_lo`, `neg_hi`, `clamp`, `abs`, `-`). One case is explicitly marked “For test purpose only” to show a non-default `op_sel`/`op_sel_hi` combination on `v_fma_mixlo_f16`, even though the comment says the normal constraint is `op_sel` all zero and `op_sel_hi` all one.

Dependencies: AMDGPU parser/encoder/printer support for DPP8 control words and modifier combination rules.

Integration role: regression coverage for the DPP8-specific encoding path and for canonical pretty-printing of abs/neg syntax with DPP8 suffixes.

Risks: the deliberate constraint-violating case is valuable but also a signal that this file partly tests encoder permissiveness/printing rather than architectural legality. If validation rules tighten, this file is likely to break first.

Study notes: DPP8 cases are much denser than the non-DPP tests because the control payload is packed into the trailing bytes; comparing the two `v_fma_mix_f32` lines isolates the effect of `clamp` and `fi`.
