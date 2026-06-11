# Research: sources/llvm-project/llvm/test/MC/AMDGPU/user-sgpr-count-gfx1250.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/user-sgpr-count-gfx1250.s`
- Purpose: Confirms accepted `.amdhsa_user_sgpr_count` values on `gfx1250` with code object v6.
- Important symbols/config: Three kernels check counts `8`, `31`, and `32` alongside minimal `next_free_*` declarations.
- Dependencies: AMDHSA metadata printer/parser for newer GPU generation and code object version.
- Integration role: Regression coverage for upper-range user SGPR count handling on a newer target.
- Risks: New-generation metadata limits can diverge from older assumptions; count `32` is the interesting boundary.
- Study notes: This is an acceptance/printer test, not a diagnostic one.
