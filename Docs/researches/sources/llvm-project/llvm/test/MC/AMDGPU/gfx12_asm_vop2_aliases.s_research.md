# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_aliases.s

Source group: `group-006825-fce2702f10ba`
Grouped report: `Docs/researches/groups/group-006825-fce2702f10ba_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_aliases.s`
Purpose: companion alias test for `+real-true16`, confirming canonical min/max spellings in true16 mode.

Important symbols/configuration:
- Single `RUN:` uses `-mattr=+wavefrontsize32,+real-true16`.
- Tests `v_min_f32`, `v_max_f32`, `v_max_f16`, `v_min_f16`, `v_max_f64`, `v_min_f64`.
- Half-precision operands use explicit lane selectors such as `v5.l`, `v1.l`, `v2.l`.

Dependencies:
- `llvm-mc` and `FileCheck`.
- Depends on true16 operand parsing for half-lane syntax.

Integration role:
- Locks down alias normalization in the true16 frontend path.
- Complements the large main VOP2 test by isolating shorthand spellings and making alias regressions easy to diagnose.

Risks:
- Like the fake16 alias file, scope is intentionally small.
- Only wave32 is exercised, so alias acceptance differences across wavefront sizes would need separate coverage.

Study notes:
- Compare directly with the fake16 alias file: same canonical targets, different source syntax for `f16`.
- The `*_num_*` canonical names appear to be the preferred printed form regardless of alias spelling.
