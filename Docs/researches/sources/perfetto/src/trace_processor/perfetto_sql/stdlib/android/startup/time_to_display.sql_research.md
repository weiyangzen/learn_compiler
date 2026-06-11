# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/time_to_display.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/startup/time_to_display.sql`
Purpose: computes startup TTID and TTFD from startup spans, frame timeline data, and `reportFullyDrawn`. Key symbols: `_startups_with_upid`, `_ttid`, `_ttfd`, `android_startup_time_to_display`; dependencies are `android.startup.startups`, `android.frames.timeline`, and `slices.with_context`. Integration role: attaches user-visible display completion metrics to each startup. Risks/study: process resolution falls back to process-name globbing, and frame selection is “first matching after/containing event” rather than a stronger causal link.
