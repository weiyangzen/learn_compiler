# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3_from_vop2_dpp8.s

Source group: `group-006871-ec593445ebbf`
Grouped report: `Docs/researches/groups/group-006871-ec593445ebbf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3_from_vop2_dpp8.s`
Purpose: MC assembler regression test for the same GFX13 VOP3-from-VOP2 instruction set, but using DPP8 lane-selection syntax instead of DPP16. It verifies encoding, canonical printing, `fi` handling, and wave32/wave64 operand legality.

Important symbols/configuration:
- The `RUN:` matrix mirrors the DPP16 file: W32/W64 encoding checks plus stderr validation for invalid operands.
- DPP8 syntax is the compact lane map `dpp8:[7,6,5,4,3,2,1,0]` or `dpp8:[0,0,0,0,0,0,0,0]`; unlike the DPP16 file, there are no `row_mask`/`bank_mask`/`bound_ctrl` fields.
- `fi` is a first-class toggle in this file: many instructions are tested twice, once defaulting to `fi:0` and once explicitly using `fi:1`, and the encoding changes from `0xe9` to `0xea` in the fifth byte.
- The same opcode coverage appears: carry/borrow, arithmetic, logic, shifts, min/max, packed convert, `ldexp`, and alias forms (`v_cvt_pkrtz...`, `v_mul_legacy...`).

Dependencies/integration role:
- Exercises LLVM AMDGPU MC support for DPP8-specific parsing and encoding layout, separate from DPP16’s richer modifier model.
- Serves as a golden test for canonical asm printer output, especially alias normalization and omission of default `fi:0`.

Risks:
- Operand-width legality remains wave-size-sensitive exactly as in the DPP16 file; the same scalar-vs-paired operand distinctions are tested and could regress independently of encoding logic.
- Because DPP8 has fewer textual modifiers, encoding regressions may be easier to miss by inspection; this file relies heavily on exact byte checks.
- Alias normalization is again part of the expected output, so printer changes can cause churn.

Study notes:
- DPP8 tests isolate the lane-permute payload from other DPP controls, making this file the clearer reference for raw VOP3+DPP8 encoding structure.
- `clamp`, source neg/abs, and output aliases are still combined with DPP8, so it is a good reference for how ordinary VOP3 modifiers coexist with the DPP8 selector.
- Compare against the DPP16 file when studying backend behavior: DPP8 focuses on lane-map encoding and `fi`, while DPP16 focuses on row/bank/bound control semantics.
