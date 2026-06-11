# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-prefetchw.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-prefetchw.s`
- Purpose/integration: validates `prefetch` and `prefetchw` as 1-uOp instructions with `MayLoad` and `MayStore`, 5-cycle latency, 0.33 throughput, and pure load-port resource pressure (`02/03/10`).
- Risks/study notes: unlike `prefetch` entries in some other files, these keep nonzero latency, so the distinction is part of the local test contract; because both forms are modeled identically, the file mostly guards opcode recognition and side-effect classification.
