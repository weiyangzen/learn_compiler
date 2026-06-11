# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-clflushopt.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-clflushopt.s`
- Purpose/integration: single-case llvm-mca check for `clflushopt (%rax)` on Alder Lake P, asserting `MayLoad`, `MayStore`, `HasSideEffects`, 3 uOps, 2-cycle latency, and broad multi-port pressure including store-related ports.
- Risks/study notes: because this is a side-effecting cache-management instruction, scheduler adjustments and memory-side-effect flags are the real regression target; any change in `MayStore`/`U` status is likely more significant than a small latency tweak.
