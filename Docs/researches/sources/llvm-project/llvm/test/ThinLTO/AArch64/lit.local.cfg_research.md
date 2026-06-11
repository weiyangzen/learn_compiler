# Research: sources/llvm-project/llvm/test/ThinLTO/AArch64/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/ThinLTO/AArch64/lit.local.cfg`
Purpose: local lit gate for AArch64 ThinLTO tests. Config: marks the directory unsupported unless `"AArch64"` appears in `config.root.targets`. Dependencies/integration: relies on parent lit config exposing registered targets; prevents target-specific tests from running on unsupported builds. Risks/study notes: uses `config.root.targets`, so behavior depends on the root config populating that collection consistently.
