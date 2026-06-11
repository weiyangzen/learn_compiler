# Research: sources/llvm-project/llvm/test/MC/AMDGPU/cfi_reloc.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/cfi_reloc.s`
Purpose: verifies CFI-generated relocations in `.eh_frame` and `.debug_frame` for AMDGPU.
Important symbols/configuration: `.cfi_sections .debug_frame, .eh_frame` around `kernel`.
Dependencies/integration: object-writer relocation kind selection differs by section: `R_AMDGPU_REL32` for `.eh_frame`, `R_AMDGPU_ABS64` for `.debug_frame`.
Risks/study notes: ABI/tooling relevant for debugger/unwinder consumers rather than codegen proper.
