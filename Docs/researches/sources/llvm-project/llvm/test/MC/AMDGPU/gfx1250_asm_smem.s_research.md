# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_smem.s

Source group: `group-006804-e0b2054d4877`
Grouped report: `Docs/researches/groups/group-006804-e0b2054d4877_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_smem.s`
Purpose: validates new GFX1250 SMEM modifiers and their encodings, with cross-generation rejection on `gfx1200`.

Important symbols/configuration: exercises `nv` and `scale_offset` on `s_load_b32` and `s_buffer_load_i8`, including immediate-offset, SGPR-offset, and `m0`-offset forms.

Dependencies: `llvm-mc`/`FileCheck`; SMEM operand parser and modifier-bit encoding.

Integration role: ensures GFX1250 exposes these modifiers in legal places and encodes them consistently across offset source forms.

Risks: modifier legality is instruction-specific. `scale_offset` and `nv` must both be rejected on older GPUs while still composing correctly on GFX1250.

Study notes: the printed syntax canonicalizes immediates to hex (`0xa`, `0x20`). The last byte changes reflect feature bits rather than opcode changes.
