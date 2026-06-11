# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/lit.local.cfg

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/lit.local.cfg`
Purpose: lit gate for X86 exegesis tests. Important bits: requires X86 target support and an `x86_64` host triple. Dependencies/integration: central host filter for runtime-sensitive X86 suites. Risks/study notes: many subprocess/perf tests rely on this gate.
