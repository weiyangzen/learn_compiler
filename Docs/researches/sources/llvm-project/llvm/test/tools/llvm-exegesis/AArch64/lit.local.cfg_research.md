# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/lit.local.cfg

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/lit.local.cfg`
Purpose: lit gating for AArch64 exegesis tests. Important bits: requires both AArch64 target support and an AArch64 host triple. Dependencies/integration: prevents runtime-sensitive exegesis tests from running cross-host. Risks/study notes: host restriction is stricter than compile-only tests elsewhere.
