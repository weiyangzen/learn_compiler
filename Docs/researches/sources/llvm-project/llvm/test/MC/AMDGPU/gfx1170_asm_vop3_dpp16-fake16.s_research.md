# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_dpp16-fake16.s

Source group: `group-006761-b26fca5099f5`
Grouped report: `Docs/researches/groups/group-006761-b26fca5099f5_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_dpp16-fake16.s`
- Purpose: exhaustive MC regression test for GFX1170 VOP3 `e64_dpp` encodings in fake16 mode, covering both conversion instructions and arithmetic/reduction instructions with DPP16 controls.
- Important configuration: `-mattr=-real-true16`; all checks are canonical `*_e64_dpp` forms with explicit DPP control words. The second `RUN:` line again verifies encode -> extract -> disassemble round-trip.
- Important symbols/configuration fields: DPP selectors `quad_perm:[...]`, `row_mirror`, `row_half_mirror`, `row_shl:n`, `row_shr:n`, `row_ror:n`, `row_share:n`, `row_xmask:n`; masks/flags `row_mask`, `bank_mask`, `bound_ctrl`, `fi`; arithmetic modifiers `clamp`, `mul:2`, `mul:4`, `div:2`; FP8/BF8 `byte_sel:n`; VOP3 `op_sel:[...]` coverage for fake16 `f16` ops.
- Dependencies and integration role: depends on the AMDGPU assembler’s DPP parser/encoder, the VOP3 operand encoder, and the disassembler’s canonical DPP pretty-printer. It is the richest visible ABI/tooling surface here because DPP bits materially change binary encoding shape.
- Risks/study notes: this file mixes many orthogonal encoding dimensions, so failures can come from DPP control packing, source-modifier packing, `op_sel` packing, or canonical printer defaults. Study it by grouping cases into “DPP selector families”, “mask/flag toggles”, and “opcode families” rather than reading sequentially.
