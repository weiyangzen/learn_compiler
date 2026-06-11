# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/event_latency_model.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/event_latency_model.ts`
- Purpose: materializes a synthetic table backing the EventLatency visualization track.
- Important symbols/config: `JANKY_LATENCY_NAME`, `EVENT_LATENCY_TABLE_DEFINITION`, `createEventLatencyModel(engine)`, CTEs `event_latencies`, `latency_stages`, `event_latency_height_per_row`, `event_latency_layout_offset`.
- Dependencies/integration: depends on Perfetto SQL modules `chrome.event_latency` and `chrome.scroll_jank.scroll_jank_intervals`, `generateSqlWithInternalLayout`, and `EVENT_LATENCY_TRACK.tableName`.
- Risks/study notes: this model merges parent EventLatency slices with descendant stage slices and computes flattened depth offsets per top-level event row. Good file to study how plugin tracks build stable SQL schemas and custom layout tables.
