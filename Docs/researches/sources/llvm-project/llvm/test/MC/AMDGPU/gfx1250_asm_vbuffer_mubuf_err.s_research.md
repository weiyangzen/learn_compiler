# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vbuffer_mubuf_err.s

Source group: `group-006805-9173f17c7a51`
Grouped report: `Docs/researches/groups/group-006805-9173f17c7a51_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vbuffer_mubuf_err.s`

Purpose: focused negative test for one parser rule: `scale_offset` must be rejected on this `buffer_load_b32` form for GFX1250.

Important symbols/configuration: a single `RUN:` line invokes failing assembly with `not llvm-mc ... -mcpu=gfx1250 -filetype=null`. `GFX1250-ERR` checks require the precise diagnostic `scale_offset is not supported for this instruction` and caret placement under the modifier.

Dependencies/integration role: this complements the large positive coverage file by pinning down operand-level validation rather than opcode encoding. It protects the AMDGPU MC parser from accidentally broadening `scale_offset` acceptance during future feature work.

Risks and study notes: because it matches exact diagnostic wording and column placement, it is fragile to parser UX changes. The test is valuable precisely because the main positive suite could otherwise hide an over-permissive parser for unsupported modifiers.
