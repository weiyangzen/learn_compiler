# Research: sources/llvm-project/llvm/test/DebugInfo/AMDGPU/dwarfdump-rel.yaml

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/AMDGPU/dwarfdump-rel.yaml`
YAML2OBJ test for `llvm-dwarfdump` handling of REL relocations in AMDGPU ELF debug sections. Important configuration is the split between `.debug_info`, `.debug_str_offsets`, and corresponding `.rel.*` sections using `R_AMDGPU_ABS32`; risk is relocation resolution bugs in non-RELA flows.
