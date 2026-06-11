# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/Mips/lit.local.cfg

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/Mips/lit.local.cfg`
Purpose: lit gate for MIPS exegesis tests. Important bits: unsupported unless `"Mips"` exists in configured targets. Dependencies/integration: target-only filter, no host restriction. Risks/study notes: indicates these tests do not require native MIPS host execution by default.
