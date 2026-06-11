# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Target/AMDGPU/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Target/AMDGPU/BUILD.gn`
Builds `AMDGPUTests` with support/target libs plus AMDGPU codegen, internal generated register-bank target, target desc/info/utils, and private include dirs. Role is target-internal AMDGPU analysis/codegen testing. Risk/study: comments document dependence on generated internals, a common source of GN drift.
