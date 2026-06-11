# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_err.s

Source group: `group-006812-248ee5c7562e`
Grouped report: `Docs/researches/groups/group-006812-248ee5c7562e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_err.s`
- Purpose: miscellaneous negative assembler test for `gfx1250`, covering non-WMMA/non-VSAMPLE target restrictions plus 64-bit literal handling.
- Important symbols/configuration: `not llvm-mc -mcpu=gfx1250 -filetype=null` with `FileCheck --check-prefixes=GFX1250-ERR`; tests include scalar memory flags, VOPD/VOPD3 form selection, 64-bit literals, `lit64(...)` syntax, and packed integer instruction modifiers.
- Coverage focus: duplicate operand modifiers like repeated `th:`/`scope:`/`nv`, illegal `quad_perm`/`dpp8` on `v_mov_b64`, VOPD form mismatches for `v_dual_cndmask_b32`, unique 64-bit literal enforcement, rejection of 64-bit literals in VOP3 or 32-bit operand positions, malformed `lit64` syntax, and invalid modifiers on `v_pk_add_min_i16`.
- Dependencies/integration role: acts as a catch-all regression suite for parser and semantic checks that are specific to newer `gfx1250` behavior but not isolated into a dedicated feature file.
- Risks: mixed concerns make failures harder to localize; the file contains duplicated invalid `v_mov_b64` cases in two places, which increases noise but also locks in behavior across contexts.
- Study notes: the 64-bit literal section is the most ABI/tooling-relevant piece here because it codifies what immediate forms are representable, where uniqueness applies, and how `lit64(...)` syntax is supposed to fail.
