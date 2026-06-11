# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-SQRTSSr.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-SQRTSSr.s`
Purpose: regression that MXCSR setup for `SQRTSSr` does not crash loop-mode latency runs. Important bits: benchmark record plus `CHECK-NOT: crashed`. Dependencies/integration: exercises floating-point environment initialization. Risks/study notes: loose output checks because the bug was a crash, not wrong YAML.
