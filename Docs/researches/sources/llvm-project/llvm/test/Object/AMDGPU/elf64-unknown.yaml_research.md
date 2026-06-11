# Research: sources/llvm-project/llvm/test/Object/AMDGPU/elf64-unknown.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/AMDGPU/elf64-unknown.yaml`
Purpose: ELF64 counterpart to the previous smoke test, checking `Format: elf64-amdgpu`. Important fields are `ELFCLASS64`, `ET_REL`, and `EM_AMDGPU`; it depends only on `yaml2obj` and `llvm-readobj`. Study note: together with the ELF32 test, this isolates class-based format dispatch from richer AMDGPU metadata.
