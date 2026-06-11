# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/AMDGPU/lit.local.cfg

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/AMDGPU/lit.local.cfg`
- Purpose: Local lit configuration that disables the AMDGPU test directory unless `AMDGPU` is present in `config.root.targets`.
- Dependencies/integration/risk/study notes: It integrates with LLVM’s lit infrastructure only. The file is trivial but important for keeping target-specific tests from failing in unsupported builds.
