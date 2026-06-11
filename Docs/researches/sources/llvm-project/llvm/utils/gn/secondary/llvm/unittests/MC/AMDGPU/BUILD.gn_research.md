# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/MC/AMDGPU/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/MC/AMDGPU/BUILD.gn`
Builds `AMDGPUMCTests` with MC/disassembler plus AMDGPU codegen, target desc/info, internal generated register-bank/searchable-table targets, and explicit `include_dirs` into AMDGPU internals. Role is target-internal MC testing. Risk/study: comments show brittle reach-ins to internal headers/generated `.inc` files.
