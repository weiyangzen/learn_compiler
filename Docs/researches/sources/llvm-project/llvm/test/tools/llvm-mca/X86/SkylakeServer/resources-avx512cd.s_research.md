# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-avx512cd.s

Source group: `group-007151-d00ceee91661`
Grouped report: `Docs/researches/groups/group-007151-d00ceee91661_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-avx512cd.s`

Purpose: llvm-mca regression test for Skylake Server’s AVX-512CD subset. It validates modeled costs for mask-to-vector broadcasts, conflict-detection instructions, and vector leading-zero-count instructions on ZMM operands.

Important symbols/configuration: the `RUN` line is the same Skylake Server `llvm-mca -instruction-tables` invocation. Stimulus covers plain register forms, memory forms, EVEX broadcast memory forms (`{1to16}`, `{1to8}`), masked forms, and zero-masked forms. The expected tables pin down instruction info and port pressure for `vpbroadcastmb2q`, `vpbroadcastmw2d`, `vpconflictd`, `vpconflictq`, `vplzcntd`, and `vplzcntq`.

Dependencies: depends on llvm-mca’s AVX-512CD instruction definitions, Skylake AVX-512 scheduler data, EVEX broadcast parsing, and FileCheck output matching. As with the other file, this is model validation rather than functional execution.

Integration role: this file isolates the CD subset because its performance profile is distinctive. `vpconflictd/q` are modeled as very expensive, many-uOp instructions, while `vplzcntd/q` and mask broadcasts are comparatively light. Keeping these cases separate makes regressions in rare AVX-512CD scheduling entries easier to localize.

Risks: the conflict instructions have unusually large expected uOp/latency numbers, so any scheduler retuning will invalidate many lines at once. Broadcast-memory forms are asserted to match regular memory forms here; if backend modeling starts distinguishing them, this test will fail broadly. Coverage is still single-CPU and purely textual.

Study notes: the visible pattern is that `vpconflictd/q` dominate port 0/1/5 pressure and have extremely poor throughput relative to the other instructions in the file, which is the main thing this test protects. `vplzcntd/q` are cheap by comparison, and mask broadcasts are essentially single-uOp checks ensuring mask-register operations are wired into the Skylake model.
