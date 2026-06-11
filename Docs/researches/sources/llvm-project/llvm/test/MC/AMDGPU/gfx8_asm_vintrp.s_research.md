# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_vintrp.s

Source group: `group-006884-a0d043e1060e`
Grouped report: `Docs/researches/groups/group-006884-a0d043e1060e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_vintrp.s`
Purpose: encoding test for GFX8 vector interpolation instructions used by the AMDGPU frontend/pixel pipeline path.

Important symbols/configuration:
- Covered instructions: `v_interp_mov_f32`, `v_interp_p1_f32`, and `v_interp_p2_f32`, all printed in canonical `_e32` form.
- Operand space is intentionally varied across:
  - destination/source VGPR extremes (`v5`, `v255`, `v1`);
  - parameter selectors (`p0`, `p10`, `p20`);
  - attribute channels (`attr0.x/y/z/w`, `attr1.x`, `attr31.x`, `attr32.x`).
- The checks show that attribute index and channel are packed into the first two bytes, while the opcode/destination live in the latter bytes.

Dependencies/integration role:
- Exercises AMDGPU parser support for interpolation-specific syntactic sugar (`pN`, `attrM.channel`) and the encoder for VINTERP e32 instructions.
- Useful as a focused regression suite for graphics-pipeline operand parsing, separate from generic VALU tests.

Risks:
- Attribute/channel packing is dense; boundary cases like `attr31` and `attr32` are exactly where bitfield width mistakes show up.
- Canonical `_e32` printing means the test also locks down mnemonic normalization, not just encoding.
- `p` operands are special syntax rather than plain registers, so parser regressions may fail before encoding is reached.

Study notes:
- `v_interp_mov_f32` uses parameter selectors directly; `v_interp_p1_f32`/`p2_f32` consume a VGPR source instead.
- The `attr0.x` through `attr0.w` sequence is the clearest way to see channel-bit movement.
- Comparing `attr31.x` to `attr32.x` is the key boundary check for attribute-number encoding.
