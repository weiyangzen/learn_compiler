# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/statsd.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/statsd.sql`
Purpose: exposes statsd atom slices and a derived table of Perfetto triggers. Key symbols: `android_statsd_atoms`, `_android_statsd_perfetto_triggers`. Integration role: general statsd-atom access point used by other modules and by users inspecting push atoms. Risks/study: only atoms on track `Statsd Atoms` are included; trigger extraction depends on `perfetto_trigger.trigger_name` being present.
