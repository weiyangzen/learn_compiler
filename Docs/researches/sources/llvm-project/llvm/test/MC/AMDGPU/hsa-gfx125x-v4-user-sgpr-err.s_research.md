# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx125x-v4-user-sgpr-err.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx125x-v4-user-sgpr-err.s`
- Purpose: negative user-SGPR limit test shared by `gfx1250` and `gfx1251`.
- Important symbols/config: `.amdhsa_user_sgpr_count 33` must exceed the 32-user-SGPR maximum.
- Dependencies: shared gfx125x validation path.
- Integration role: pairs with the positive gfx1250/gfx1251 tests to pin the ceiling.
- Risks/study notes: extremely narrow; valuable because positive files use the near-limit value `32`.
