# Research: sources/mold/third-party/tbb/src/tbb/misc_ex.cpp

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/misc_ex.cpp`
- Purpose: OS-specific implementation of hardware concurrency and affinity-related helpers, including dynamic linking to external APIs.
- Important symbols: `AvailableHwConcurrency`, `destroy_process_mask`, `affinity_helper`, Windows processor-group helpers (`NumberOfProcessorGroups`, `FindProcessorGroupIndex`, `MoveThreadIntoProcessorGroup`).
- Dependencies: `misc.h`, `dynamic_link.h`, platform syscalls/APIs, and optionally libiomp symbol `kmp_set_thread_affinity_mask_initial`.
- Integration role: supplies the real runtime view of usable CPUs, honoring process affinity masks and processor groups.
- Risks: behavior is platform-complex and path-dependent; Linux/Unix mask sizing loops can fall back after syscall failures; Windows group math and `calculate_numa` heuristics are nontrivial and sensitive to large systems.
