# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop1_t16_err.s

Source group: `group-006861-89d5b253bfa5`
Grouped report: `Docs/researches/groups/group-006861-89d5b253bfa5_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop1_t16_err.s`
- Purpose: negative assembler test for invalid GFX13 true16/E32 operand combinations; it ensures bad forms are rejected with diagnostics instead of silently assembling.
- Configuration: `RUN:` uses `not llvm-mc ... 2>&1 | FileCheck`, with `--implicit-check-not=error` to ensure only expected errors appear; target is again `gfx1310` with `+real-true16`.
- Important visible symbols: failures cover invalid register classes/ranges (`v128`, `v255`, `v199` in contexts where they are disallowed), invalid immediates, unsupported `.l`/`.h` placements, and illegal combinations of `_e32` instructions with `quad_perm` or `dpp8`. Expected diagnostics are mainly `invalid operand for instruction` and `operands are not valid for this GPU or mode`.
- Coverage shape: the file mirrors many opcodes from the positive true16 set (`v_ceil_f16_e32`, `v_cos_f16_e32`, conversions, `v_floor_f16_e32`, `v_rcp_f16_e32`, `v_sqrt_f16_e32`, etc.), but flips them into unsupported operand patterns to pin parser/validator behavior.
- Dependencies/integration role: this guards the AMDGPU MC operand validator and diagnostic emission paths, complementing the positive asm tests by enforcing architectural constraints that affect binary-tooling correctness.
- Risks/study notes: these checks are tightly coupled to exact diagnostic wording and source-column locations, so refactors in parsing or error reporting can cause noisy failures; the file proves rejection for listed cases only, not completeness of all invalid forms; study it as a map of operand restrictions for true16 `_e32` instructions and modifier incompatibilities.
