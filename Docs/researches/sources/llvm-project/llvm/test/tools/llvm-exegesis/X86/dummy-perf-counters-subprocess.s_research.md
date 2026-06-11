# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/dummy-perf-counters-subprocess.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/dummy-perf-counters-subprocess.s`
Purpose: negative test for incompatible exegesis flags. Important bits: `-execution-mode=subprocess` combined with `-use-dummy-perf-counters` must error. Dependencies/integration: command-line validation layer only. Risks/study notes: helps document supported execution-mode/perf-counter combinations.
