# Research: sources/llvm-project/llvm/test/ThinLTO/AMDGPU/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/ThinLTO/AMDGPU/lit.local.cfg`
Purpose: target gate for AMDGPU ThinLTO tests. Config: `config.unsupported = True` unless `"AMDGPU"` is in `config.root.targets`. Dependencies/integration: lit-only filter to keep the suite aligned with configured backends. Risks/study notes: simple and low risk.
