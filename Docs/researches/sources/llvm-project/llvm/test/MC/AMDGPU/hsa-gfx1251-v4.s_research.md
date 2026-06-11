# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx1251-v4.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx1251-v4.s`
- Purpose: same coverage pattern as gfx1250 but for `gfx1251`, mainly validating stepping-specific target identity while preserving descriptor behavior.
- Important symbols/config: identical kernel set and directive coverage, but `.amdgcn.gfx_generation_stepping` must print `1`.
- Dependencies: target-ID decoding for gfx generation/minor/stepping and shared gfx125x descriptor rules.
- Integration role: ensures `gfx1251` maps to same descriptor semantics as `gfx1250` while exposing distinct stepping metadata/builtin values.
- Risks/study notes: mostly duplicate-by-design; drift between 1250 and 1251 support would show up here first.
