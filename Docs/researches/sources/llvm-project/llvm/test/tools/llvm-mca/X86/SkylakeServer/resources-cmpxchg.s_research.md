# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-cmpxchg.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-cmpxchg.s`
- Purpose: tests heavy atomic compare-exchange forms `cmpxchg8b`/`cmpxchg16b`, with and without explicit `lock`.
- Important symbols/config: checks expect very high uOp counts and latencies (14/19 uOps; 16/23 cycles) plus both load/store flags.
- Dependencies/integration: exercises complex memory RMW modeling and lock-prefixed instruction parsing under `llvm-mca`.
- Risks/study notes: `lock` does not change the expected modeled numbers here, so this file is effectively asserting that both spellings share the same SKX resource model. High complexity makes it sensitive to scheduler refactors.
