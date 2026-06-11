# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/event_latency_description.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/event_latency_description.sql`
Purpose: static dictionary of EventLatency stage descriptions. Important symbols: table `chrome_event_latency_stage_descriptions` populated from a `VALUES` list of stage names and prose descriptions. Dependencies: none beyond SQL literals. Integration role: reference/annotation data, later joined by jank-cause mapping. Risks/study notes: this is documentation-as-data; spelling/wording issues do not affect execution but can mislead downstream UI or reporting.
