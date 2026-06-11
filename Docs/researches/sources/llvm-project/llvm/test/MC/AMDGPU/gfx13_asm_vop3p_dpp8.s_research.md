# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3p_dpp8.s

Source group: `group-006872-336de4ab2a5d`
Grouped report: `Docs/researches/groups/group-006872-336de4ab2a5d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3p_dpp8.s`
- Purpose: MC test for GFX13 VOP3P instructions using DPP8 swizzles, again centered on `v_fma_mix_*` forms and their `_e64_dpp` disassembly.
- Important configuration: same `RUN:` pattern as the DPP16 file, validating encode plus disassemble round-trip on `gfx1310`.
- Important symbols: `v_fma_mix_f32`, `v_fma_mix_f32_bf16`, `v_fma_mixhi_bf16`, `v_fma_mixlo_bf16`, `v_fma_mixlo_f16`.
- Important controls covered: `dpp8:[...]`, `fi:1`, `clamp`, operand abs/neg syntax, and explicit `op_sel` / `op_sel_hi` combinations.
- Dependencies: AMDGPU MC support for DPP8 operand parsing and printer normalization.
- Integration role: validates the compact DPP8 control encoding separately from regular VOP3P and DPP16 forms; this is where lane-map syntax and modifier bit packing are exercised together.
- Risks: one comment explicitly says a case exists “for test purpose only” where `OP_SEL` / `OP_SEL_HI` values violate the usual expectation, so the file intentionally checks raw encoding behavior more than ISA-policy enforcement. Like the DPP16 file, it lacks negative tests.
- Study notes: useful for seeing how source modifiers survive through DPP printing. The checked output preserves abs/neg canonicalization and shows that DPP8 lane maps are treated as first-class suffix operands in the disassembler.
