# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/cpu-pinning-execution-mode.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/cpu-pinning-execution-mode.s`
Purpose: negative test that in-process execution mode rejects benchmark CPU pinning. Important bits: expects explicit error for `--benchmark-process-cpu=0` with `-execution-mode=inprocess`. Dependencies/integration: command-line policy check around execution backends. Risks/study notes: small but important subprocess-vs-inprocess distinction.
