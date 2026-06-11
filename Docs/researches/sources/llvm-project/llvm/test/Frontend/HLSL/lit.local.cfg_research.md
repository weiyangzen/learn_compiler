# Research: sources/llvm-project/llvm/test/Frontend/HLSL/lit.local.cfg

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Frontend/HLSL/lit.local.cfg`
Purpose: gates HLSL frontend tests on backend availability. Configuration requires either `"DirectX"` or `"SPIRV"` in `config.root.targets`. Dependencies/integration: lit target filtering. Risks/study notes: minimal but explains why HLSL tests may disappear on certain builds.
