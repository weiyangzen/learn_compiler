# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_sop1.s

Source group: `group-006804-e0b2054d4877`
Grouped report: `Docs/researches/groups/group-006804-e0b2054d4877_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_sop1.s`
Purpose: covers GFX1250 SOP1/SOP1-like additions, aliases, and feature gating versus `gfx1200`.

Important symbols/configuration: new PC-manipulation instructions (`s_add_pc_i64`, `s_get_pc_i64`, `s_set_pc_i64`, `s_swap_pc_i64`, `s_rfe_i64`), alias spellings (`*_b64` forms), message-return ops, shader-cycle read, and barrier-related ops (`s_barrier_signal`, `s_get_barrier_state`, `s_wakeup_barrier`).

Dependencies: `llvm-mc`, `FileCheck`, `%extract-encodings` for round-trip on some content.

Integration role: asserts new scalar control-flow and synchronization instructions exist only on GFX1250, and that alias spellings disassemble to canonical names.

Risks: PC-relative immediate width selection is subtle here: small immediates inline, larger ones spill to literal words, and 64-bit literals use extended encoding. Message-id availability is another likely regression point.

Study notes: `s_add_pc_i64` accepts register, inline immediate, 32-bit literal, and 64-bit literal forms. Barrier operands accept negative immediates and `m0`, so operand-class handling is broader than plain unsigned immediates.
