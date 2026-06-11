# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/lit.local.cfg

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/lit.local.cfg`
- Purpose: lit gate for ELF AMDGPU objdump tests.
- Dependencies/integration/risk/study notes: Like the other `lit.local.cfg` files, it only checks target availability. No binary-format semantics, but necessary test harness scoping.
