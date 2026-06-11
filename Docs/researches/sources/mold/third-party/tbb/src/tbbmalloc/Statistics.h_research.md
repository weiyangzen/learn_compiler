# Research: sources/mold/third-party/tbb/src/tbbmalloc/Statistics.h

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/Statistics.h`
Optional compile-time statistics collection for allocator events.

- Important symbols/configuration: `counter_type` and `common_counter_type` enumerate tracked events; under `COLLECT_STATISTICS`, `statistic[MAX_THREADS][NUM_OF_BINS+1]` stores counts, `STAT_increment` updates them, `initStatisticsCollection` enables logging from env, and `STAT_print` writes per-thread log files.
- Dependencies: expects macros like `COLLECT_STATISTICS`, `MALLOCENV_COLLECT_STATISTICS`, `USE_PTHREAD`, and stdio/process APIs.
- Integration role: debug/analysis support for understanding allocator behavior by bin and thread, not part of the allocator fast path when disabled.
- Risks: fixed-size global arrays cap reporting at `MAX_THREADS`; no synchronization is shown around counter updates; file output names are process/thread-derived and can collide across runs.
- Study notes: because all logic is macro-gated, verify whether `COLLECT_STATISTICS` is enabled anywhere before treating this as active code.
