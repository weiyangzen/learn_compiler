# Research: sources/llvm-project/llvm/test/MC/AMDGPU/max-branch-distance.s

Source group: `group-006898-72837bbb2f27`
Grouped report: `Docs/researches/groups/group-006898-72837bbb2f27_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/max-branch-distance.s`
- Purpose: negative assembler test proving `s_branch` immediate range enforcement.
- Important configuration: assembling to object must fail, and `FileCheck` expects `branch size exceeds simm16`.
- Important symbols/structure: `.fill 32768, 4, 0x0000007e` pads the block with `v_nop` words so the backward branch to `LBB0_0` exceeds the signed 16-bit branch displacement.
- Dependencies/integration: depends on layout/fixup computation in the AMDGPU MC assembler, not instruction encoding detail.
- Risks/study notes: this is a boundary-condition regression test; if instruction sizes or branch-range calculation change, this file will catch off-by-one errors in displacement accounting.
