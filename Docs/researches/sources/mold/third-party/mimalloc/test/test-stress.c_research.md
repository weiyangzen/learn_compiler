# Research: sources/mold/third-party/mimalloc/test/test-stress.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/test-stress.c`
Purpose: multi-threaded stress harness that simulates real workloads with varied allocation sizes, pointer transfers across threads, object retention, thread churn, optional heap walking, and sanitizer-scaled workloads.

Important symbols/configuration: tunables `THREADS`, `SCALE`, `ITER`, `allow_large_objects`, `use_one_size`, and `main_participates`; `custom_*` macros can switch between mimalloc and system malloc; transfer buffer uses `atomic_exchange_ptr`; `alloc_items` writes/checks a per-block cookie pattern.

Dependencies/integration: uses public mimalloc APIs for allocation, stats, abandoned-block visiting, and options; thread backends are split between Win32 and pthreads, with C/C++ atomics for pointer exchange.

Risks/study notes: not a benchmark despite timing-like structure; correctness depends on deterministic metadata pattern checks and realistic thread scheduling; this file stresses abandonment/reclaim logic in `segment.c` more directly than unit tests do.
