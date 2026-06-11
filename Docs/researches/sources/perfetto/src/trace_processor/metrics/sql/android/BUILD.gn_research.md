# Research: sources/perfetto/src/trace_processor/metrics/sql/android/BUILD.gn

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/BUILD.gn`
Purpose: enumerates Android SQL metric sources compiled into the metrics bundle.

Important symbols/configuration: large `perfetto_sql_source_set("android")` list; includes top-level metrics, helper SQL, jank submodules, startup helpers, power profiles, and repeated templated SQL files.

Dependencies/integration: file list is effectively the Android metric registry reachable by `RUN_METRIC`.

Risks: duplicate `process_counter_span_view.sql` entry suggests mild maintenance drift; path correctness is critical because `RUN_METRIC` resolves by path string.

Study notes: useful inventory of available Android metrics and helper scripts.
