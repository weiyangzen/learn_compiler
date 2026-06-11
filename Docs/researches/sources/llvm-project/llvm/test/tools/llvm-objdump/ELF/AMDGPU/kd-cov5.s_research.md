# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-cov5.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-cov5.s`
- Purpose: Tests AMDHSA kernel-descriptor disassembly across code object versions 4, 5, and 6, specifically the presence of `.amdhsa_uses_dynamic_stack` only on COV5+. It also checks that an explicit objdump COV override is ignored when the object itself carries a newer version.
- Dependencies/integration/risk/study notes: Important directives are `.amdhsa_code_object_version`, `.amdhsa_kernel`, `.amdhsa_next_free_vgpr`, and `.amdhsa_next_free_sgpr`. Study note: this is about version-sensitive pretty-print semantics rather than raw bytes.
