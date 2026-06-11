# Research: sources/llvm-project/llvm/test/Object/AMDGPU/elf32-unknown.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/AMDGPU/elf32-unknown.yaml`
Purpose: minimal smoke test that an `EM_AMDGPU` ELF32 relocatable object is recognized as `elf32-amdgpu`. Important configuration is just `Class: ELFCLASS32`, little-endian data, `ET_REL`, and `EM_AMDGPU`; integration is `yaml2obj` to `llvm-readobj`. Study note: this guards format identification independently of AMDGPU-specific flags or OSABI fields.
