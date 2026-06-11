# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-fsgsbase.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-fsgsbase.s`
- Purpose: tests FSGSBASE read/write base-register instructions (`rdfsbase`, `rdgsbase`, `wrfsbase`, `wrgsbase`) in 32-bit and 64-bit forms.
- Important symbols/config: all eight forms are expected to be 1 uOp, latency 100, throughput 0.25, marked as both load and store with side effects.
- Dependencies/integration: depends on special-register instruction decoding and privileged/stateful instruction modeling in `llvm-mca`.
- Risks/study notes: the model is intentionally coarse and pessimistic. If special-register semantics or metadata flags change, every check line will move together.
