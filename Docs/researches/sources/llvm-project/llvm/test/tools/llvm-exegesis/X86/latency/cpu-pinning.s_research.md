# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/cpu-pinning.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/cpu-pinning.s`
Purpose: positive test that subprocess CPU pinning still produces latency measurements. Important bits: `--benchmark-process-cpu=0` with `-execution-mode=subprocess`, checked only for a measurement record. Dependencies/integration: exercises subprocess launcher plus perf measurement. Risks/study notes: intentionally loose because exact numeric latency is unstable.
