# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-cmpxchg.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-cmpxchg.s`
Purpose: regression for wide compare-and-exchange memory forms. Important symbols/config: `cmpxchg8b`, `cmpxchg16b`, and their `lock`-prefixed variants; all are modeled as load+store ops with large uOp counts and throughput 2.75/4.00. Dependencies/integration: validates complex memory-transaction scheduling and instruction-table flags for atomic primitives. Risks/study notes: the checks show `lock` forms matching unlocked metrics exactly, which is useful as a model snapshot but may underrepresent real hardware serialization; `cmpxchg16b` is significantly more expensive than `cmpxchg8b`.
