# Research: sources/llvm-project/llvm/test/Object/AMDGPU/elf-header-flags-sramecc.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/AMDGPU/elf-header-flags-sramecc.yaml`
Purpose: validates AMDGPU SRAM ECC feature-bit encoding alone and in combination with a machine flag and XNACK. Important symbols are `EF_AMDGPU_FEATURE_SRAMECC_V3`, `EF_AMDGPU_FEATURE_XNACK_V3`, and `EF_AMDGPU_MACH_AMDGCN_GFX900`; the three YAML docs exercise flag ordering and `EF_AMDGPU_MACH_NONE` canonicalization in `obj2yaml`. Risk/study note: mixed feature/machine bitsets are ABI-sensitive, so any canonical ordering or default-machine changes would break this test.
