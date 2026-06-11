# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/middle-half.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/middle-half.s`
Purpose: smoke test for middle-half repetition modes in latency benchmarks. Important bits: `middle-half-duplicate` and `middle-half-loop` both just need to produce latency measurements; retries are allowed due to occasional negative values. Dependencies/integration: repetitor mode coverage. Risks/study notes: numerical instability is known and documented.
