# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp8_from_vop2.s

Source group: `group-006784-2f66c4882df2`
Grouped report: `Docs/researches/groups/group-006784-2f66c4882df2_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp8_from_vop2.s`
- Purpose: true16 counterpart to the prior file, testing GFX11 VOP2-derived DPP8 encodings with explicit half-lane syntax and wave-size-dependent operand legality.
- Configuration: the same four negative `RUN:` patterns are used, but with `+real-true16`; `W32`/`W64` still gate validity of carry/condition operands, while `GFX11` verifies exact encodings.
- Important symbols/patterns: f16 binary ops now use `.l`/`.h` operands and expand to printed `op_sel` tuples, including three-bit patterns on plain binary f16 ops and four-bit patterns on `v_fmac_f16_e64_dpp`. The covered instruction set largely mirrors the fake16 file: adds/subs, min/max, multiplies, `v_ldexp_f16`, packed conversion, logical ops, carry-chain ops, and `v_cndmask_b32`.
- Dependencies/integration role: this file ties together three assembler behaviors at once: DPP8 modifier parsing, true16 lane-selection encoding, and wave32/wave64 register-class validation for scalar carry/condition operands.
- Risks/study notes: the printed normalized form is part of the contract here, especially for `op_sel`, aliases, and canonical modifier ordering. If studying true16 encoding details, this file is the most informative of the group because it shows how operand lane spelling changes the emitted control bits while leaving the rest of the DPP8 structure stable.
