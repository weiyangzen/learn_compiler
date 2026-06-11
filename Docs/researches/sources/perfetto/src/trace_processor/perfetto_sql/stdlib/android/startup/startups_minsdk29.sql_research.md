# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startups_minsdk29.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startups_minsdk29.sql`
Purpose: detects SDK29-32 startups by partitioning trace time around `MetricsLogger` launch-observer events. Key symbols: `_activity_intent_received`, `_activity_intent_recv_spans`, `_startup_partitions`, `_activity_intent_startup_successful`, `_startups_minsdk29`; dependency is `android.startup.startup_events`. Integration role: mid-era startup detector that upgrades raw launching events with intent-start and success markers. Risks/study: it assumes exactly one launching event per intent partition and only keeps partitions with a success event.
