# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_exp.s

Source group: `group-006764-d896ef9cbf57`
Grouped report: `Docs/researches/groups/group-006764-d896ef9cbf57_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_exp.s`
- Purpose: encoding test for GFX11 `exp` instructions and modifier printing/canonicalization.
- Configuration: positive `llvm-mc -triple=amdgcn -mcpu=gfx1100 -show-encoding` run with plain `FileCheck`.
- Important symbols/patterns: export targets `mrt0`, `mrtz`, `prim`, `pos0`, `dual_src_blend0`; modifiers `done`/`nodone` and `row_en`/`norow_en`. The checks show how these flags affect the second encoding byte.
- Dependencies/integration: relies on export target mapping, flag encoding, and pretty-printer normalization.
- Risks covered: incorrect flag-bit placement, wrong target IDs, or non-canonical printing when explicit negated modifiers are used.
- Study notes: `nodone` and `norow_en` are accepted but canonicalized away in output; positive forms are only printed when set. `prim` and `dual_src_blend0` encode slightly differently from `mrt*`/`pos*`, visible in the target byte and flag byte.
