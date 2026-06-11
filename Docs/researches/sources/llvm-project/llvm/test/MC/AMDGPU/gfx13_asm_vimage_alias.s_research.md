# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vimage_alias.s

Source group: `group-006860-8aae6423f65c`
Grouped report: `Docs/researches/groups/group-006860-8aae6423f65c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vimage_alias.s`

Purpose: focused alias test for GFX13 image atomic mnemonics.

Important symbols/configuration:
- Same `llvm-mc`/round-trip harness as the main VIMAGE test, but only for aliases.
- Verifies that source mnemonics like `image_atomic_add`, `image_atomic_sub`, `image_atomic_smin`, `image_atomic_umin`, `image_atomic_smax`, `image_atomic_umax`, `image_atomic_inc`, and `image_atomic_dec` assemble to the canonical spellings `*_uint`, `*_min_int`, `*_min_uint`, etc.

Dependencies/integration role:
- Depends on the same AMDGPU MC/disassembler path as `gfx13_asm_vimage.s`.
- Guards the user-facing assembler surface: aliases are accepted on input while the disassembler prints the normalized canonical mnemonic.

Risks:
- Coverage is intentionally narrow: one 1D form, `dmask:0x1`, no cache/thread/scope modifiers, no `a16`/`d16`/`tfe`.
- Because it only checks canonicalization, it would not catch broader operand-format regressions already covered in the larger VIMAGE test.

Study notes:
- This file is best read as a mnemonic-normalization supplement to the main VIMAGE suite, not as an independent behavioral matrix.
