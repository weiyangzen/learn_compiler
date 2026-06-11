# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/monitor_contention.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/monitor_contention.sql`
Purpose: parses Java monitor-contention slices, links blocking/blocked threads, computes monotonic duration, derives contention chains, and summarizes blocking-thread states. Key symbols: many parsing functions (`android_extract_android_monitor_contention_*`), `android_monitor_contention`, `_children/_parents/_isolated`, `android_monitor_contention_chain`, thread-state summary views, and `android_monitor_contention_graph`; dependency is `android.suspend`. Integration role: turns verbose slice names into a lock-contention graph with binder-context and chain relationships usable in UI or profiling. Risks/study: heavily name-format-dependent, older Android versions may lack blocking TIDs, and chain construction relies on temporal overlap heuristics between contentions.
