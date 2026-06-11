# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_ds.s

Source group: `group-006804-e0b2054d4877`
Grouped report: `Docs/researches/groups/group-006804-e0b2054d4877_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_ds.s`
Purpose: exhaustive MC assembler regression for GFX1250 DS/LDS instructions, mostly validating exact encodings plus some feature-gating against `gfx1200`.

Important symbols/configuration: `llvm-mc -triple=amdgcn -mcpu=gfx1250 -show-encoding`; negative path uses `not llvm-mc ... -mcpu=gfx1200`. The file covers plain DS ops, return-value variants, 32/64-bit forms, packed FP16/BF16 atomics, swizzle syntax, new barrier DS ops, and newly gated `f64` DS atomics.

Dependencies: `llvm-mc` and `FileCheck`; visible dependence is on AMDGPU MC opcode/operand parsing and alias canonicalization.

Integration role: this is a broad contract test for assembler syntax, operand packing, opcode bytes, alias printing, and GPU-family availability. It also checks canonical pretty-printing, e.g. `offset:0` omitted in output and legacy aliases normalized to newer spellings.

Risks: very high blast radius because the file mixes many operand classes and alias families. Likely regressions are offset packing, VGPR tuple alignment, return-destination placement, synonym drift (`ds_read*` -> `ds_load*`, `ds_write*` -> `ds_store*`, `ds_wrxchg*` -> `ds_storexchg*`), and accidental enablement/disablement of GFX1250-only opcodes such as async/barrier DS ops and DS `f64` arithmetic.

Study notes: visible patterns include 8-byte DS encodings, `offset` as unsigned 16-bit for many ops, `offset0/offset1` split fields for 2-address forms, canonical alias collapse for read/write names, and explicit edge cases with `v255` and top-end register tuples to stress register encoding boundaries.
