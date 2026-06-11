# Research: sources/mold/third-party/mimalloc/src/stats.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/src/stats.c`
Purpose: owns mimalloc’s statistics counters, merging, formatted printing, JSON export, and lightweight process timing/info collection.

Important symbols/configuration: `mi_stat_update` distinguishes thread-local stats from `_mi_stats_main` and uses atomics only for the shared main aggregate; `_mi_stats_print` emits the human-readable report; `mi_stats_get_json` serializes `_mi_stats_main`; timing uses `_mi_prim_clock_now` and `mi_process_info` overlays platform data onto allocator-derived committed memory fields.

Dependencies/integration: depends on atomic helpers, platform primitives from `mimalloc/prim.h`, `_mi_stats_main`, bin-size helpers like `_mi_bin_size`, and allocator APIs like `mi_rezalloc` for dynamic JSON buffers.

Risks/study notes: peak/current accounting across merged thread stats is approximate by design; `mi_stat_counter_print_avg` divides `total` by itself, so it prints `1.0 avg` for any nonzero counter, which looks intentionality-suspicious; JSON/human output reflects main-aggregate state only after merge/reset discipline.
