# Research: sources/llvm-project/llvm/test/MC/AMDGPU/isa-version-pal.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/isa-version-pal.s`
- Purpose: target-ID compatibility test for PAL, using both legacy `.amd_amdgpu_isa` and `.amdgcn_target`.
- Important symbols/config: valid PAL path must print `.amd_amdgpu_isa "amdgcn-amd-amdpal--gfx802"`; unknown/HSA/gfx803 runs must fail.
- Dependencies: PAL target-id validation and legacy directive aliasing.
- Integration role: confirms PAL still honors both directive spellings and enforces option matching.
- Risks/study notes: useful reference for coexistence of old and new ISA directives.
