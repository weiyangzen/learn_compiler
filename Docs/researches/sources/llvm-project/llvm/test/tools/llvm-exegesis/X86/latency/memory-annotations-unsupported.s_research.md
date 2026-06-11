# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-unsupported.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-unsupported.s`
Purpose: negative test that memory/snippet annotations are only accepted in subprocess mode. Important bits: annotation in a default execution-mode run must trigger a front-end error. Dependencies/integration: validates execution-mode gating before snippet execution. Risks/study notes: parser accepts the annotation syntax, then mode validation rejects it.
