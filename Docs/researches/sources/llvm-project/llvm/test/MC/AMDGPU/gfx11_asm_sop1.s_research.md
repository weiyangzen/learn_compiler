# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_sop1.s

Source group: `group-006768-65ed762be8ae`
Grouped report: `Docs/researches/groups/group-006768-65ed762be8ae_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_sop1.s`
- Purpose: exhaustive GFX11 SOP1 encoding/alias test covering scalar unary ops, saveexec/wrexec control-flow helpers, move/PC ops, bit operations, count/scan ops, and message-return instructions.
- Important symbols/configuration: `llvm-mc -show-encoding -mcpu=gfx1100` plus `FileCheck` locks exact encodings. The file exercises many operand classes: scalar singles, scalar pairs, `exec[_lo/_hi]`, `vcc[_lo/_hi]`, `m0`, `ttmp`, `null`, `src_scc`, inline immediates, and 32-bit literal constants.
- Coverage: notable themes are canonical aliasing (`s_andn1_*` -> `s_and_not0_*`, `s_ff1_*` -> `s_ctz_*`, `s_flbit_*` -> `s_cls_*`/`s_clz_*`, `s_orn*_*` -> `s_or_not*_*`), 32-bit vs 64-bit forms, and destination legality for special registers including `null` and `vcc`.
- Dependencies/integration role: this is a cornerstone assembler regression test for SOP1 opcode tables, operand decoding, alias canonicalization, and emitted binary encodings on GFX11.
- Risks: enormous surface area means high maintenance cost; a single alias-printing policy change or register-number remap can invalidate many checks. It tests encoding legality, not execution semantics.
- Study notes: read by opcode family rather than linearly. The main value is in the operand matrix and alias canonicalization rules, especially where textual mnemonics intentionally collapse to one canonical printed form.
