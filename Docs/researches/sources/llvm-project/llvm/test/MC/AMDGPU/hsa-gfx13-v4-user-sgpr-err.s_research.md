# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx13-v4-user-sgpr-err.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx13-v4-user-sgpr-err.s`
- Purpose: negative limit test for gfx13 user SGPR count.
- Important symbols/config: same structure as gfx125x error file, but `-mcpu=gfx1310`.
- Dependencies: gfx13 descriptor validator.
- Integration role: confirms gfx13 keeps the 32-user-SGPR cap in v4 descriptors.
- Risks/study notes: minimal surface; mainly guards against accidental carryover of older limits.
