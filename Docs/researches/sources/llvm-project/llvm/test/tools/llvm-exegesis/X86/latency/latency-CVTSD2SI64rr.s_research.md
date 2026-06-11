# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-CVTSD2SI64rr.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-CVTSD2SI64rr.s`
Purpose: regression that exegesis does not crash on `CVTSD2SI64rr` with large config search. Important bits: no fine-grained checks beyond presence of a benchmark record. Dependencies/integration: targets a previously failing setup/liveness-tracking path. Risks/study notes: pure crash-prevention test.
