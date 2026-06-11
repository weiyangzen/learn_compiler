# Research: sources/mold/third-party/xxhash/cli/xsum_bench.c

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/xxhash/cli/xsum_bench.c`
- Purpose: benchmarking engine behind `xxhsum` bench modes for multiple xxHash variants, including aligned/unaligned, seeded, secret-based, and streaming forms.
- Important symbols/config: `g_hashesToBench`, `g_testIDs`, `k_testIDs_default`, `g_nbIterations`; timing policy via `TIMELOOP`, `TIMELOOP_MIN`, `XXH_1ST_SPEED_TARGET`; helpers `XSUM_benchHash`, `XSUM_benchMem`, `XSUM_benchFiles`, `XSUM_benchInternal`.
- Dependencies/integration: uses `xsum_output`, `xsum_sanity_check`, `xsum_os_specific`, and `xxhash.h`; optionally includes x86 dispatch. It allocates aligned buffers manually and populates `g_benchSecretBuf` for XXH3 secret-mode benches.
- Risks: uses `clock()` for portability, so benchmark precision is intentionally adaptive but still coarse. Memory sizing logic (`XSUM_findMaxMem`) is heuristic and may behave differently across constrained environments.
- Study notes: the file documents which hash entry points the CLI considers benchmarkable and how it normalizes results. `g_testIDs` is the switchboard for selecting aligned vs unaligned benchmark cases.
