# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-abnormal-exit-code.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-abnormal-exit-code.s`
Purpose: validates user-facing error reporting when the benchmark subprocess exits with a nonzero code. Important bits: snippet just performs Linux `exit(127)` via `syscall`, and exegesis must report an unknown exit code. Dependencies/integration: subprocess executor and child-status translation. Risks/study notes: pure error-path test.
