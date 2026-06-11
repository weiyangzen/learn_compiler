# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vsample_err.s

Source group: `group-006812-248ee5c7562e`
Grouped report: `Docs/researches/groups/group-006812-248ee5c7562e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vsample_err.s`
- Purpose: negative test asserting that many image sampling/gather instructions are not supported on `gfx1250`.
- Important symbols/configuration: `not llvm-mc -mcpu=gfx1250 -filetype=null` with `FileCheck --check-prefix=GFX1250-ERR`; instructions span `image_gather4*`, `image_get_lod`, `image_msaa_load`, and many `image_sample*` variants.
- Coverage focus: unsupported opcode families across different suffix combinations such as `_b`, `_cl`, `_c`, `_d`, `_lz`, `_o`, `_g16`, and mixed coordinate arities/register tuple shapes.
- Dependencies/integration role: validates target-feature gating in the AMDGPU assembler; it ensures unsupported image instructions fail early and consistently for this GPU.
- Risks: the file mostly checks opcode rejection, not fine-grained operand validation, so future support enablement would invalidate many lines at once; diagnostic text is repeated and therefore sensitive to wording churn.
- Study notes: the breadth of suffix coverage suggests the backend shares a common feature gate for these instruction families rather than special-casing each spelling independently.
