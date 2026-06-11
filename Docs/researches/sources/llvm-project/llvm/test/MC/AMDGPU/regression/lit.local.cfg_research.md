# Research: sources/llvm-project/llvm/test/MC/AMDGPU/regression/lit.local.cfg

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/regression/lit.local.cfg`
Purpose: local test gating so this directory is unsupported when LLVM was not built with the AMDGPU target. Important symbols/configuration: one conditional on `config.root.targets` flips `config.unsupported = True`. Dependencies/integration: affects lit discovery/execution only, not assembly behavior. Risks/study notes: minimal infrastructure file, but it explains why this subtree is target-conditional.
