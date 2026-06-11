# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_t16_promote.s

Source group: `group-006863-fff29239ce82`
Grouped report: `Docs/researches/groups/group-006863-fff29239ce82_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_t16_promote.s`
- Purpose: positive promotion test for true16 VOP2 instructions that cannot stay in compact form with `v255` operands. It verifies that the assembler widens them to `e64` or `e64_dpp` automatically.
- Important configuration: `RUN` uses `llvm-mc -mcpu=gfx1310 -mattr=+real-true16 -show-encoding` and `FileCheck --implicit-check-not=_e32`, so the core assertion is “emit widened encoding, never compact `_e32`”.
- Important symbols and forms: the file covers plain VOP2 mnemonics plus DPP16 (`quad_perm`) and DPP8 spellings. The checked disassembly always canonicalizes to `_e64` or `_e64_dpp`, and the encodings expand from 8-byte non-DPP forms to 12-byte DPP forms. It varies `v255.l` in destination, source 0, and source 1 positions.
- Dependencies/integration role: this is the companion to `gfx13_asm_vop2_t16_err.s`. Together they specify the assembler contract: explicit compact forms with these operands are illegal, but generic mnemonics must promote into legal widened encodings.
- Risks: promotion logic is easy to break because it depends on operand position and modifier family. DPP promotion is especially sensitive since it combines widened instruction encoding with appended DPP control words.
- Study notes: the clearest evidence of promotion is that source stays written as `v_add_f16 ...`, but the checked printer output becomes `v_add_f16_e64` or `v_add_f16_e64_dpp`. The `--implicit-check-not=_e32` guard is important: it prevents accidental fallback to a compact form that still happens to assemble.
