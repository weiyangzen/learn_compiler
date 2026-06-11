# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1.s

Source group: `group-006770-20b9f68b9b0e`
Grouped report: `Docs/researches/groups/group-006770-20b9f68b9b0e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1.s`
- Purpose: the main exhaustive positive MC suite for GFX11 VOP1 instructions under `+real-true16`.
- Important symbols/config: the large comment block defines the operand taxonomy being instantiated in the file: `SRC16/32/64`, `OPS16/32/64`, `OPS_32_16`, `OPS_32_64`, `OPS_64_32`. Coverage spans 16/32/64-bit instructions, packed `.l/.h` destinations/sources, scalar/vector/special-register sources, inline literals, and both `e32` and `e64` forms.
- Important behavioral checks: canonical aliases such as `v_cvt_flr_i32_f32 -> v_cvt_floor_i32_f32`, `v_cvt_rpi_i32_f32 -> v_cvt_nearest_i32_f32`, `v_ffbh_i32 -> v_cls_i32`, `v_ffbh_u32 -> v_clz_i32_u32`, `v_ffbl_b32 -> v_ctz_i32_b32`; `v_mov_b16_e64` also checks `op_sel` printing for high/low halves.
- Dependencies/integration: this is a broad regression net over AMDGPU VOP1 parsing, register-class validation, canonical printer output, literal encoding expansion, packed-half encoding, and destination special cases like `v_readfirstlane_b32`.
- Risks/study notes: very brittle by design; any opcode renumbering, alias-policy change, or operand-printer tweak will fail many lines. For study, this file is the clearest visible map of how true16 lane syntax, 64-bit register pairs, special scalar sources, and literal encodings are expected to behave on GFX11.
