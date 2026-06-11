# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_flat.s

Source group: `group-006874-f5e8cb828bf3`
Grouped report: `Docs/researches/groups/group-006874-f5e8cb828bf3_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_flat.s`
Purpose: MC encoding regression test for GFX7 FLAT memory instructions, especially atomics and scalar-width load/store forms.

Important symbols/configuration:
- `RUN: llvm-mc -triple=amdgcn -mcpu=bonaire -show-encoding %s | FileCheck %s`
- Covers `flat_atomic_*` families, including `_x2` variants and return-value (`glc`) forms.
- Covers loads/stores for byte/short/dword and vector widths (`dwordx2/x3/x4`), signed/unsigned narrow loads, and cache modifiers `glc`/`slc`.
- Boundary register coverage uses `v255`, address pairs like `v[254:255]`, and wide data tuples like `v[252:255]`.

Dependencies:
- LLVM AMDGPU FLAT instruction encoder/parser, especially operand arity, address-pair handling, cache modifier bits, and wide register tuple validation.
- `FileCheck` for exact encodings.

Integration role:
- Locks down opcode-bit differences between plain, `glc`, and `slc` forms.
- Verifies distinction between non-returning atomics and returning atomics, plus `_x2` width scaling.
- Exercises FLAT address operand conventions where memory addresses live in a VGPR pair and data/result widths vary by opcode.

Risks:
- This is positive-only coverage; invalid tuple sizes, illegal alignment assumptions, or forbidden modifier combinations are not tested here.
- Register contiguity edge cases are sampled but not exhaustive.
- `glc` is overloaded as both cache-control and return-value trigger for atomics, so misreadings are easy without backend context.

Study notes:
- Many atomics differ by one opcode bit between plain, `glc`, and `slc` forms.
- `_x2` forms move from `0xdc` to `0xdd` encodings and require doubled data/result register spans.
- Load/store width is reflected in opcode selection, while the address pair layout stays stable across most forms.
