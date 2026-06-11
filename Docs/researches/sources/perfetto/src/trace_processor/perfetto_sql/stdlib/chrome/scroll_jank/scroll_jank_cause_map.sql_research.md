# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_jank_cause_map.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_jank_cause_map.sql`
Purpose: provides a static mapping from EventLatency stages to human-readable suspected jank causes across process/thread domains. Important symbols: table `chrome_scroll_jank_cause_descriptions` and view `chrome_scroll_jank_causes_with_event_latencies` joining those descriptions with `chrome_event_latency_stage_descriptions`. Dependencies: `chrome.event_latency_description`. Integration role: annotation/reference data for tooling or reports that explain stage-level jank diagnoses. Risks/study notes: this is heuristic documentation, not computed attribution; multiple rows can map to the same stage.
