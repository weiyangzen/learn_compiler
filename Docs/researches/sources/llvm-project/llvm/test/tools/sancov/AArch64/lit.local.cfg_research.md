# Research: sources/llvm-project/llvm/test/tools/sancov/AArch64/lit.local.cfg

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/sancov/AArch64/lit.local.cfg`
Purpose: target gating for sancov AArch64 tests. Important config: marks directory unsupported unless `AArch64` backend is registered in `config.root.targets`. Integration role: keeps coverage-tool tests architecture-aware. Study note: purely harness configuration, no runtime logic.
