# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_unsymbolized_args.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_unsymbolized_args.sql`
- Purpose: finds unsymbolized native symbol references embedded in Chrome Mojo event args and emits symbolization lookup tuples.
- Important symbols: `RUN_METRIC('android/unsymbolized_frames.sql')`; `chrome_unsymbolized_args_view`; joins rel_pc and mapping_id args back to `mangled_stack_profile_mapping`.
- Dependencies/integration: depends on the Android unsymbolized-frame helper for build-id mapping normalization.
- Risks/study notes: rows with empty `build_id` are dropped; it only covers a specific arg schema (`chrome_mojo_event_info...native_symbol.*`).
