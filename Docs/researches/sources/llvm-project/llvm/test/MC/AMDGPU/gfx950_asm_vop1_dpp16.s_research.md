# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_asm_vop1_dpp16.s

Source group: `group-006887-718ff2702680`
Grouped report: `Docs/researches/groups/group-006887-718ff2702680_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_asm_vop1_dpp16.s`
- Purpose: verifies `gfx950` DPP16 encoding support for `v_prng_b32`.
- Important symbols/configuration: single `RUN` line checks encodings under `GFX950`; visible DPP controls are `quad_perm`, `row_half_mirror`, `row_mirror`, `row_ror`, `row_shl`, `row_shr`, with default `row_mask:0xf bank_mask:0xf`.
- Dependencies/integration: covers the assembler’s DPP operand parser and encoding packing for VOP1+DPP forms.
- Risks/study notes: narrow file but useful because DPP syntax is bitfield-heavy; if defaults or mnemonic pretty-printing change, this test will catch it immediately.
