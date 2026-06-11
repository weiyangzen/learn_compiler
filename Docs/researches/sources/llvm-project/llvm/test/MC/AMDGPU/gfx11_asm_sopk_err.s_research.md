# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_sopk_err.s

Source group: `group-006769-026d840937c5`
Grouped report: `Docs/researches/groups/group-006769-026d840937c5_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_sopk_err.s`

This is the negative test companion for SOPK wait-counter forms. It invokes `not llvm-mc ... -filetype=null` and checks exact diagnostics with `FileCheck`, using `--implicit-check-not=error:` and `--strict-whitespace` to ensure only the intended failures appear.

Important symbols and coverage:
- Tests invalid first operands for `s_waitcnt_vscnt`, `s_waitcnt_vmcnt`, `s_waitcnt_expcnt`, and `s_waitcnt_lgkmcnt`.
- The expected diagnostic in every case is `error: src0 must be null`, with caret-position verification on the offending operand.

Dependencies and integration role:
- Depends on AMDGPU assembler operand validation and diagnostic text stability.
- Integrates as parser/validator coverage complementing the positive `gfx11_asm_sopk.s` cases, ensuring the assembler rejects syntactically plausible but ISA-invalid waitcnt forms.

Risks and study notes:
- This file is narrow by design; it only checks one rule family.
- Because it asserts exact wording and whitespace, small diagnostic formatting changes can break it even when behavior is still correct.
- It is useful as the clearest visible statement in this subset that GFX11 `s_waitcnt_*` SOPK instructions require `null` in `src0`.
