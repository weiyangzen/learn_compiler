# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vintrp.s

Source group: `group-006877-a90b62b50b8c`
Grouped report: `Docs/researches/groups/group-006877-a90b62b50b8c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vintrp.s`

Purpose: focused encoding test for GFX7 vector interpolation (`VINTRP`) instructions used in shader attribute interpolation.

Important symbols/configuration:
- Same `llvm-mc`/`FileCheck` harness targeting `bonaire`.
- Covered mnemonics are `v_interp_mov_f32`, `v_interp_p1_f32`, and `v_interp_p2_f32`.
- Operand dimensions being tested:
  - Destination/source VGPR extremes such as `v5`, `v255`, `v1`.
  - Interpolation parameters `p0`, `p10`, `p20`.
  - Attribute selectors `attr0` through `attr32`.
  - Channel selectors `.x/.y/.z/.w`.
- Encodings demonstrate how attribute index and channel pack into the middle bytes, while opcode family distinguishes `mov`, `p1`, and `p2`.

Dependencies/integration role:
- Depends on AMDGPU assembler support for shader interpolation syntax, attribute numbering, parameter token parsing, VGPR numbering, and VINTRP opcode emission.
- Important for frontend/compiler backends that lower shader interpolation operations into textual assembly or test MC-layer round-tripping.

Risks:
- The file is compact and useful, but coverage is narrow: only `f32` variants and a small set of parameter values are visible.
- Attribute boundary checks (`attr31`, `attr32`) are valuable because numbering transitions often expose off-by-one bugs.
- Interpolation parameter tokens (`p0`, `p10`, `p20`) are domain-specific syntax and therefore susceptible to parser regressions.

Study notes:
- `v_interp_mov_f32` uses parameter and attribute selectors directly; `p1/p2` variants instead take a VGPR source plus attribute selector.
- The jump from `attr31` to `attr32` is the most informative edge case in the file.
- This is a good reference for understanding how AMDGPU textual interpolation operands map into compact 4-byte encodings.
