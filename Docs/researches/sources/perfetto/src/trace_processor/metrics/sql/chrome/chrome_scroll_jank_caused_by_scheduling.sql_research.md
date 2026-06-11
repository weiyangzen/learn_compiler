# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_scroll_jank_caused_by_scheduling.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_scroll_jank_caused_by_scheduling.sql`
- Purpose: identifies scroll jank intervals plausibly caused by bursts of short non-Java main-thread tasks.
- Important symbols/config: parameter `{{dur_causes_jank_ms}}`; `chrome_input_to_browser_longer_intervals`; `chrome_task_barrages_per_interval`; final `chrome_scroll_jank_caused_by_scheduling`.
- Dependencies/integration: runs `chrome/chrome_input_to_browser_intervals.sql`; depends on `chrome_tasks` naming and thread typing.
- Risks/study notes: excludes `java` and `choreographer` task types and tasks over 8ms by design, so it targets scheduler-barrage theory rather than all scroll jank causes.
