# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-LEA64_32r.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-LEA64_32r.s`
Purpose: tests multi-config latency snippet generation for `LEA64_32r` and output-file truncation behavior. Important bits: two expected configs (`0(...)` and `42(...)`), repeated invocations into the same benchmarks file, and `CHECK-COUNTS-COUNT-2` for exactly two benchmark records. Dependencies/integration: validates config enumeration and benchmark-file overwrite semantics. Risks/study notes: strong regression coverage for file I/O plus config search.
