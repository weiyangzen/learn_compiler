# Research: sources/llvm-project/llvm/test/MC/AMDGPU/elf-notes-verify-r600.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/elf-notes-verify-r600.s`
Purpose: negative availability test on the `r600` architecture. Important directives are `.amd_amdgpu_hsa_metadata`, `.amd_amdgpu_isa "r600"`, and `.amd_amdgpu_pal_metadata`, all expected to fail for different reasons. Dependencies are architecture gating plus OS gating in directive parsing. Integration role: keeps AMDGPU-specific note/ISA directives out of the older R600 backend. Risks/study notes: useful for distinguishing “non-amdgcn architecture” errors from “wrong OS” errors.
