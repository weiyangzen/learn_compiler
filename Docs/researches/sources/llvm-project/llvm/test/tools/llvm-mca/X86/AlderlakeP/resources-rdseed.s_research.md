# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-rdseed.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-rdseed.s`
- Purpose/integration: same pattern as `rdrand`, but for `rdseedw/l/q`; it asserts 25 uOps, 7.00 throughput, side effects, and extreme latency (`1381` for word, `100` for dword/qword) with a slightly different port-pressure mix from `rdrand`.
- Risks/study notes: `rdseed` and `rdrand` being similar but not identical is the key contract; if a refactor deduplicates them too aggressively, this test should catch the loss of separate scheduler characterization.
