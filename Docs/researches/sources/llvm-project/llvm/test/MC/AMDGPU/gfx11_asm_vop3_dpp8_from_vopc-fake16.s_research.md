# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp8_from_vopc-fake16.s

Source group: `group-006785-7b7828309203`
Grouped report: `Docs/researches/groups/group-006785-7b7828309203_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp8_from_vopc-fake16.s`

Purpose: MC assembler regression test for GFX11 AMDGPU VOP3 DPP8 forms derived from VOPC compare ops when `-real-true16` is disabled. It validates both accepted encodings and rejected operand forms across `wavefrontsize32` and `wavefrontsize64`.

Important symbols/configuration:
- `RUN:` lines drive `llvm-mc` with `-triple=amdgcn -mcpu=gfx1100`, toggling `+wavefrontsize32` vs `+wavefrontsize64`, always with `-real-true16`.
- `not llvm-mc` is intentional: the file expects some diagnostics in each mode, and `FileCheck` filters for the specific success/error lines.
- Check prefixes:
  - `W32`/`W64` verify disassembly+encoding success cases.
  - `W32-ERR`/`W64-ERR` verify operand rejection points with `--implicit-check-not=error:` to catch unexpected extra failures.
  - `GFX11` covers mode-independent successful encodings for `null` destination cases.
- Instruction families covered are broad but systematic: `v_cmp_*_e64_dpp` over `f16/f32/i16/i32/u16/u32`, including aliases like `v_cmp_tru_*` mapping to `v_cmp_t_*`.
- Operand dimensions under test:
  - destination class changes with wave size: single SGPR / `vcc_lo` / `vcc_hi` / `ttmp15` are valid in W32, while SGPR pairs / `vcc` / `ttmp[14:15]` are valid in W64.
  - source modifiers: unary negation, absolute value, combined `-|...|`.
  - extra flags: `fi:0/1`, `clamp`, `dpp8:[...]`.
  - boundary-ish registers: `s105`, `v255`, `ttmp15`, `null`.

Dependencies:
- Depends on LLVM MC AMDGPU assembler behavior, `FileCheck`, and auto-generated check formatting from `utils/update_mc_test_checks.py`.
- The file is purely declarative test input; no local helper macros or includes are visible.

Integration role:
- Acts as a conformance matrix for how fake16 compare op spellings are lowered/validated in the assembler for DPP8 VOP3 encoding on GFX11.
- Protects ABI/tooling-relevant behavior: exact machine encodings, accepted destination register classes, operand modifier bit placement, and alias canonicalization.
- Especially important for backend changes touching AMDGPU operand typing, wave-size semantics, or compare instruction alias tables.

Risks:
- Extremely repetitive and auto-generated, so manual edits are error-prone and likely to desynchronize neighboring cases.
- Because the test intentionally mixes valid and invalid lines, a misplaced check prefix or line-number reference can make failures misleading.
- The coverage is broad but pattern-based; if assembler semantics change for only a narrow subtype, this file may be noisy to debug because many cases share the same structure.

Study notes:
- Read it as a matrix, not line-by-line: each compare opcode is exercised against the same destination-mode split between W32 and W64.
- The core rule exposed by the file is destination width sensitivity to wavefront size: 32-bit EXEC-style results use scalar singles in W32 and pairs in W64.
- Alias normalization is visible where `v_cmp_tru_*` checks print back as `v_cmp_t_*`.
- The `null` destination cases are useful anchors because they avoid W32/W64 divergence and show the raw encoding layout for source modifiers, `clamp`, and DPP8 fields.
