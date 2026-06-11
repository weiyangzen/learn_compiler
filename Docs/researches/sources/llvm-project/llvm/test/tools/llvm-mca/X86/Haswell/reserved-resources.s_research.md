# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/reserved-resources.s

Source group: `group-007113-2412f07475f2`
Grouped report: `Docs/researches/groups/group-007113-2412f07475f2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/reserved-resources.s`

- Purpose: single-instruction stress test for `fxrstor (%rsp)` to ensure `llvm-mca` models reserved resources and heavy microcoded behavior correctly on Haswell.
- Important structure/config: `RUN:` invokes `llvm-mca -iterations=100`; checks expect one instruction repeated 100 times, making total-cycle and total-uOp drift obvious.
- Visible model facts: `fxrstor` is modeled as 90 uOps, latency 64, reciprocal throughput 16.50, both load and store, plus side effects; per-iteration pressure is very large on load ports 2/3 and noticeable on ports 0/1/5/6.
- Dependencies/integration: ties together X86 instruction-table modeling, side-effect flags, memory behavior, and `FileCheck` output formatting for aggregate statistics and per-instruction resource pressure.
- Risks/study notes: highly brittle to legitimate scheduler-model retuning; because only one instruction is present, any change in reserved-resource handling, micro-op expansion, or memory-port accounting will immediately break the file.
