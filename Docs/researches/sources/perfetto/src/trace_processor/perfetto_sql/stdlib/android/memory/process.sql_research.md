# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/process.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/process.sql`
Purpose: joins per-process RSS/swap memory with OOM-adjuster intervals. Key symbols: virtual table `_mem_ooms_sj`, final table `memory_oom_score_with_rss_and_swap_per_process`; dependencies are `android.oom_adjuster` and `linux.memory.process`. Integration role: exposes process memory transitions keyed by either OOM score changes or memory changes, with both raw counters and reason metadata. Risks/study: correctness relies on `_memory_rss_and_swap_per_process_table` interval quality from the Linux memory module.
