# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startups_maxsdk28.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/startups_maxsdk28.sql`
Purpose: detects pre-SDK29 startups using launching slices and `activityResume`/first-frame heuristics. Key symbols: `_startups_maxsdk28`; dependencies are `android.frames.timeline`, `android.startup.startup_events`, `slices.with_context`. Integration role: legacy startup detector for older Android traces. Risks/study: hot starts are inferred indirectly from `activityResume`, so overlap filtering against warm/cold launches is important and still heuristic.
