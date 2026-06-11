# Research: sources/llvm-project/llvm/test/MC/AMDGPU/elf-notes-verify-amdgcn.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/elf-notes-verify-amdgcn.s`
Purpose: negative availability test for metadata directives on a plain `amdgcn` triple. It checks `.amd_amdgpu_hsa_metadata` and `.amd_amdgpu_pal_metadata` reject on non-matching OSes. Dependencies are directive gating by OS environment rather than architecture alone. Integration role: prevents metadata note directives from silently assembling under the wrong binary format. Risks/study notes: tiny file, but it documents that “AMDGPU architecture” is insufficient; OS flavor matters.
