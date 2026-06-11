# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-clwb.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-clwb.s`
- Purpose: verifies `clwb` modeling on Skylake Server.
- Important symbols/config: checks expect 1 uOp, latency 5, throughput 0.5, both load/store flags, and no explicit `U` side-effect flag despite being cache-management related.
- Dependencies/integration: covers another memory-system instruction path in `llvm-mca` and the SKX scheduler tables.
- Risks/study notes: notable contrast with `clflushopt`: fewer uOps and simpler port usage, so this file helps catch accidental unification of the two instructions’ models.
