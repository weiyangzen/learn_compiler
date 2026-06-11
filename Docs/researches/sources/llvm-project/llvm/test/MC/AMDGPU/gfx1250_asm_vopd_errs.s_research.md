# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vopd_errs.s

Source group: `group-006812-248ee5c7562e`
Grouped report: `Docs/researches/groups/group-006812-248ee5c7562e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vopd_errs.s`
- Purpose: negative MC test for `gfx1250` VOPD assembly rules; it asserts both the error class and the exact caret location for malformed dual-issue instructions.
- Important symbols/configuration: `// RUN: not llvm-mc -triple=amdgcn -mcpu=gfx1250 ... | FileCheck %s -check-prefix=GFX12`; instruction families include `v_dual_*`, especially `v_dual_fmamk_f32`, `v_dual_fmaak_f32`, `v_dual_fma_f32`, `v_dual_fmac_f32`, `v_dual_cndmask_b32`, `v_dual_add_f64`.
- Coverage focus: unique-literal enforcement, KImm-vs-literal diagnostic preference, constant-bus restrictions, implicit `vcc` counting, even/odd destination pairing, distinct destination requirements, VGPR bank conflicts, VOPD3 literal-placement limits, and unsupported `ABS`/modifier forms.
- Dependencies/integration role: depends on `llvm-mc` parser/validator behavior and `FileCheck` line-sensitive diagnostics; this is a regression fence for AMDGPU assembler legality checks rather than encoding generation.
- Risks: very brittle to wording or caret-position changes; the file intentionally duplicates near-identical cases to pin down which operand gets blamed, so validator refactors can break many checks without semantic regressions.
- Study notes: the file effectively documents the VOPD legality model for `gfx1250` by examples, especially how assembler diagnostics prioritize “last bad literal” and how VOPD/VOPD3 bank and bus rules differ.
