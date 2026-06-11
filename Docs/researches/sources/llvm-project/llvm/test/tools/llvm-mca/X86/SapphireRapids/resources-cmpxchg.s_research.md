# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-cmpxchg.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-cmpxchg.s`
Covers heavy atomic-ish memory instructions `cmpxchg8b/16b` with and without explicit `lock`. The visible model treats locked and unlocked forms identically here, with very high uOp counts and broad port pressure, so the test is guarding llvm-mca’s internal instruction-table entry rather than semantic locking behavior. Study note: because only memory forms exist, this is pure side-effect/memory-system scheduling coverage.
