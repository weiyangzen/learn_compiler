# Research: sources/llvm-project/llvm/test/Object/AMDGPU/elf-header-flags-xnack.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/AMDGPU/elf-header-flags-xnack.yaml`
Purpose: checks AMDGPU XNACK feature-bit serialization with and without an explicit GFX801 machine. Important config is `EF_AMDGPU_FEATURE_XNACK_V3` plus `EF_AMDGPU_MACH_AMDGCN_GFX801`, with `yaml2obj` producing ELF64 AMDGPU and `obj2yaml` normalizing the no-machine case to `EF_AMDGPU_MACH_NONE`. Risk/study note: the test is small but specifically guards canonical flag rendering and feature/machine coexistence.
