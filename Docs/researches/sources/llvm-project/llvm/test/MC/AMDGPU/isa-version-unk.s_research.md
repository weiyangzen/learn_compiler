# Research: sources/llvm-project/llvm/test/MC/AMDGPU/isa-version-unk.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/isa-version-unk.s`
- Purpose: counterpart target-ID test for `amdgcn-amd-unknown`.
- Important symbols/config: valid unknown triple prints `.amd_amdgpu_isa "amdgcn-amd-unknown--gfx802"`; PAL/HSA or wrong GPU must fail.
- Dependencies: target-id parser for unknown OSABI plus consistency checks.
- Integration role: completes the HSA/PAL/unknown matrix so all three OSABI modes are covered.
- Risks/study notes: pairs naturally with the HSA and PAL files; same directive text can be legal or illegal depending on triple.
