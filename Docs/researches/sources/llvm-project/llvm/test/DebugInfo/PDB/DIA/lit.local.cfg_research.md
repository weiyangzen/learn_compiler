# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/DIA/lit.local.cfg

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/DIA/lit.local.cfg`
Feature gate for DIA-backed PDB tests: `config.unsupported = not config.have_dia_sdk`. Dependency is external DIA SDK presence rather than target support.
