# Research: sources/perfetto/src/traced/probes/ftrace/predefined_tracepoints.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/predefined_tracepoints.cc`
Purpose: builds predefined atrace-like category-to-tracepoint maps for ftrace configuration, with accessibility filtering on top. Most helpers create `base::FlatSet<GroupAndName>` per category by mixing “all events in group from translation table” with hardcoded vendor/kernel event names.

Important symbols/configuration: `GeneratePredefinedTracePoints` defines categories like `gfx`, `sched`, `freq`, `memory`, etc.; `GenerateMemoryTracePoints` switches between synthetic `rss_stat_throttled` and `kmem/rss_stat` based on `Tracefs::SupportsRssStatThrottled`; `GetAccessiblePredefinedTracePoints` uses either `format` readability or `enable` writability depending on whether generic `set_event` is available. Integration role: this is the category expansion layer used to turn user-facing atrace categories into concrete ftrace events. Risks/study notes: the file is intentionally partly hardcoded and can drift from Android’s `atrace.cpp`; accessibility filtering is conservative but only as accurate as `Tracefs` capability probes.
