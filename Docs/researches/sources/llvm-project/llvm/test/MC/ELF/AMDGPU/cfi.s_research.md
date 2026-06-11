# Research: sources/llvm-project/llvm/test/MC/ELF/AMDGPU/cfi.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/AMDGPU/cfi.s`
Purpose: validates `.debug_frame` emission and relocations for AMDGPU ELF. Important directives are `.cfi_sections .debug_frame`, `.cfi_startproc`, `s_nop 0`; integration is non-CPU-target CFI support, with risk around relocation kinds (`R_AMDGPU_ABS32/ABS64`) and section layout.
