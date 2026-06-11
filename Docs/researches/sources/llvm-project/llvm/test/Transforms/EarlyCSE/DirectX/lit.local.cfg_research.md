# Research: sources/llvm-project/llvm/test/Transforms/EarlyCSE/DirectX/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/EarlyCSE/DirectX/lit.local.cfg`
Purpose: DirectX EarlyCSE target gate with `.ll` suffix restriction. Config: `config.suffixes = [".ll"]`; unsupported unless `"DirectX"` is in `config.root.targets`. Integration/risk: slightly mixed gating style but otherwise standard.
