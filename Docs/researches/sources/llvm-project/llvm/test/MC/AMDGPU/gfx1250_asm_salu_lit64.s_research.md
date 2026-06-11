# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_salu_lit64.s

Source group: `group-006804-e0b2054d4877`
Grouped report: `Docs/researches/groups/group-006804-e0b2054d4877_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_salu_lit64.s`
Purpose: checks 64-bit literal support in SALU instructions on GFX1250, including encode/decode round-trip.

Important symbols/configuration: two `RUN` lines verify assembly encoding and disassembly stability. Visible literal markers are `0xfe` for true 64-bit literal payloads and `0xff` for ordinary 32-bit literal cases.

Dependencies: `llvm-mc`, `%extract-encodings`, `FileCheck`; SALU literal parsing and printer canonicalization.

Integration role: validates that SALU ops can now embed 64-bit immediates, and that aliases/disassembly remain canonical (`s_andn2_b64` prints as `s_and_not1_b64`, `s_orn2_b64` as `s_or_not1_b64`).

Risks: ambiguity between 32-bit and 64-bit immediates is the main issue. Printer behavior must preserve meaning, especially when the same textual number could fit shorter encodings.

Study notes: `lit64(...)` is explicitly tested, while plain `0x777` prefers the short 32-bit-literal encoding. The file also shows that mixed literal/register operand order is supported across arithmetic, logic, shifts, bitfield extract, and select.
