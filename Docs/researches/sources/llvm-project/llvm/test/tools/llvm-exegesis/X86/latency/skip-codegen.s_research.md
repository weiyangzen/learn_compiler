# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/skip-codegen.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/skip-codegen.s`
Purpose: checks when `assembled_snippet` is emitted across benchmark phases. Important bits: `assemble-measured-code` and `prepare-and-assemble-snippet` must include hex, while `prepare-snippet` must leave it empty. Dependencies/integration: front-end phase plumbing and output serialization. Risks/study notes: very useful when refactoring phase boundaries.
