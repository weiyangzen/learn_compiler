# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-register-pair.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-register-pair.s`
AMDGPU-specific test for `.cfi_llvm_register_pair`, validating emitted `.eh_frame` bytes and relocation type `R_AMDGPU_REL32`. It covers target-specific unwind extensions for split/pair register state.
