# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_sopk.s

Source group: `group-006804-e0b2054d4877`
Grouped report: `Docs/researches/groups/group-006804-e0b2054d4877_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_sopk.s`
Purpose: minimal coverage for GFX1250 `s_call_i64` in SOPK form and its alias.

Important symbols/configuration: `s_call_i64 s[0:1], 4660` and alias `s_call_b64` must encode identically; `gfx1200` must reject the instruction.

Dependencies: `llvm-mc`/`FileCheck`.

Integration role: pins opcode availability and alias normalization for the call-immediate scalar instruction.

Risks: small file, but it protects alias handling and GPU-family enablement. A rename or disassembler canonicalization change would show here.

Study notes: only the 16-bit immediate form is covered; no extra modifier logic is involved.
