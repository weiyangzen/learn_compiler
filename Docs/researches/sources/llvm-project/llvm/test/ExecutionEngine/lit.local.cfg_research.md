# Research: sources/llvm-project/llvm/test/ExecutionEngine/lit.local.cfg

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/lit.local.cfg`
Purpose: top-level ExecutionEngine test gating. It disables tests on native targets `Sparc` and `Hexagon`, on non-native/cross builds, and on `zos` triples. Dependencies/integration: lit config controls suite eligibility before individual tests run. Risks/study notes: important for understanding missing coverage on unsupported hosts.
