# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vexport.s

Source group: `group-006858-fce6a51916c0`
Grouped report: `Docs/researches/groups/group-006858-fce6a51916c0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vexport.s`
Purpose: MC encoding test for GFX13 `export` instructions, covering export targets, channel masks, source register placement, and control flags.

- Configuration again uses `llvm-mc` encode plus disassemble round-trip on `gfx1310`.
- Important symbols/configuration are export targets `mrt0..mrt7`, `mrtz`, `pos0`, `pos4`, `prim`, `dual_src_blend0/1`, and `param0..param31`; source operands can be vector registers or `off`, and flags `done` and `row_en` toggle control bits.
- Dependencies are the AMDGPU export instruction parser/printer and target-number mapping.
- Integration role: this file is a compact contract for how high-level export syntax maps to packed target IDs, channel enable mask bits, and per-channel VGPR fields. It is relevant to shader ABI correctness because export encodings determine how color/position/parameter results are written.
- Risks: coverage focuses on representative targets and flag combinations, not all invalid combinations or all parameter/position ranges. It also does not test semantic restrictions between shader stages; it is purely MC-level encoding validation.
- Study notes: the first encoding byte tracks enabled channels via the `off`/`vN` pattern, while later bytes hold target selection and VGPR numbers. Disassembly canonicalizes source order as `export target, src0, src1, src2, src3`, even if the source text was written in the same style already.
