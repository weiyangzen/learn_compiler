# Research: sources/llvm-project/llvm/test/Object/AMDGPU/elf-header-flags-mach.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/AMDGPU/elf-header-flags-mach.yaml`
Purpose: exhaustive round-trip test for AMDGPU ELF `e_flags` machine encodings across legacy `r600` 32-bit objects and `amdgcn` 64-bit objects. Important visible config is the `<BITS>`/`<MACH>` template expanded by `sed`, the `EF_AMDGPU_MACH_*` enum coverage, and the expected `llvm-readobj`/`obj2yaml` spellings and numeric values; integration is through `yaml2obj`, `llvm-readobj`, and `obj2yaml`. Risk/study note: this is a large golden table, so enum renumbering, string spelling changes, or adding new machines requires synchronized updates in both forward and reverse checks.
