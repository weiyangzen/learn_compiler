# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx12-v4-user-sgpr-err.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx12-v4-user-sgpr-err.s`
- Purpose: focused negative test for gfx12 user-SGPR count limit under HSA v4.
- Important symbols/config: `.amdhsa_user_sgpr_count 17` with expected error “found 17, but only 16 are supported.”
- Dependencies: gfx12-specific kernel-descriptor validator, especially user SGPR budgeting.
- Integration role: isolates one architectural limit so broader descriptor tests do not need to carry this failure mode.
- Risks/study notes: limit is architecture-specific; if reserved/system SGPR accounting changes, this diagnostic may need synchronized updates.
