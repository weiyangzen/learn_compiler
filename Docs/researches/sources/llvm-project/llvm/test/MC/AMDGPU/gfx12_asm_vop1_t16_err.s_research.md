# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop1_t16_err.s

Source group: `group-006823-373bc3b7e662`
Grouped report: `Docs/researches/groups/group-006823-373bc3b7e662_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop1_t16_err.s`
Purpose: negative MC test for GFX12 in real true16 mode (`-mattr=+real-true16`). It checks that lane-qualified half-register operands (`.h`/`.l`) and some whole-register fake16-style forms are rejected for these VOP1 `_e32` spellings.

Important symbols/configuration: the `RUN:` line mirrors the first file with `not llvm-mc ... -filetype=null` and `FileCheck`. The operand surface is dominated by `.h` and `.l` selectors on destinations and/or sources (`v128.h`, `v255.l`, `v199.h`, etc.), plus DPP8 and `quad_perm` variants. It covers the same general VOP1 families as the fake16 error test, and additionally includes `v_swap_b16_e32` selector cases.

Dependencies/integration role: this is a parser/validator regression test for true16 sub-dword register syntax in the AMDGPU assembler. It guards the boundary between true16 lane addressing and the older fake16 whole-register aliasing rules.

Risks: like the other negative test, it is brittle to exact diagnostic wording and columns. Because the file is only negative coverage, it documents what must fail but not what the accepted true16 spelling should be.

Study notes: most failures are `invalid operand for instruction`, which suggests selector-level rejection rather than pure mode mismatch. One notable exception is `v_trunc_f16_e32 v128, 0xfe0b`, which fails with `operands are not valid for this GPU or mode`; that helps distinguish whole-register fake16-style misuse from `.h`/`.l` parse failures. The repeated DPP and `quad_perm` cases show that subregister selectors are not accepted with those operand forms here.
