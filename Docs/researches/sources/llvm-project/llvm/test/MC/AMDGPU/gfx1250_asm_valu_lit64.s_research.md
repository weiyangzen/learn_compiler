# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_valu_lit64.s

Source group: `group-006804-e0b2054d4877`
Grouped report: `Docs/researches/groups/group-006804-e0b2054d4877_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_valu_lit64.s`
Purpose: validates 64-bit literal support in VALU `e32` forms on GFX1250, with encode/disassemble round-trip and canonical printing rules.

Important symbols/configuration: covers unary FP64 ops, binary FP64 ops, compare/comparex families, decimal and hex literals, inlineable special constants, and `lit64(...)` disambiguation. As in SALU, `0xfe` marks true 64-bit literal payloads while `0xff` is used when the value can be represented via the shorter literal path.

Dependencies: `llvm-mc`, `%extract-encodings`, `FileCheck`; VALU literal parser, constant folding/classification, and disassembler printer.

Integration role: this is the main regression net for GFX1250’s extended VALU literal model, especially FP64 operations using `e32` syntax.

Risks: biggest hazards are misclassifying a value as inlineable/32-bit/lit64, losing sign/zero-extension semantics, or printing an ambiguous short hex form. Compare opcode families also stress operand ordering and destination classes (`vcc_lo` vs comparex implicit exec update).

Study notes: the file explicitly documents the shortening rule for literals representable in 32 bits, tests well-known inline constants like `0.15915494309189532`, and uses `lit64(0x7b)` plus a tiny denormal-like value to force unambiguous 64-bit printing.
