# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-clwb.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-clwb.s`
- Purpose/integration: same style as `resources-clflushopt.s`, but for `clwb (%rax)`; it asserts 3 uOps, side effects, load/store flags, and the same broad port footprint with a longer modeled latency of 5 cycles.
- Risks/study notes: this file mainly guards that `clwb` remains distinct from `clflushopt` in latency while sharing the same resource class; if the backend merges them accidentally, this test should fail cleanly.
