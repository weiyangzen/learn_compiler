# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vimage.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vimage.s`
Purpose: positive tests for new gfx1250 tensor image-style instructions `tensor_load_to_lds` and `tensor_store_from_lds`. Important symbols are `th:` and `scope:` cache/memory-order modifiers, plus 2-operand and 4-operand SGPR tuple forms. Dependencies include dual GPU gating: gfx1250 must assemble with specific encodings, while gfx1200 must reject them as unsupported. Integration role: verifies feature enablement is tied to the correct subtarget and that printer/encoder handle SGPR block operands and modifier bits. Study note: the encodings suggest these instructions live in a new image/memory format rather than VFLAT/VMEM proper.
