# Research: sources/perfetto/src/trace_processor/metrics/sql/android/process_mem.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/process_mem.sql`
Builds reusable per-process memory spans and OOM-scored joins from included Android/Linux memory modules plus process OOM score data. Important outputs are `anon_rss_span`, `file_rss_span`, `shmem_rss_span`, `swap_span`, `anon_and_swap_span`, `rss_and_swap_span`, `java_heap_span`, and virtual joins like `*_by_oom_span`; dependencies include `android.memory.process`, `linux.memory.process`, `android/process_oom_score.sql`, and templated `process_counter_span_view.sql` for Java heap. Integration role is shared memory plumbing for later aggregated/unaggregated memory metrics; study note: Java heap is optional and only present if the `Heap size (KB)` counter exists.
