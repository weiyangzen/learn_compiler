# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startups_minsdk33.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startups_minsdk33.sql`
Purpose: detects SDK33+ startups from `launchingActivity#...` async slices and completion instants. Key symbols: `_startup_async_events`, `_startup_complete_events`, `_startups_minsdk33`. Integration role: modern startup detector using explicit startup IDs and completion markers with type labels. Risks/study: excludes `completed-same-process` and relies on exact slice-name encodings for startup id, package, and type.
