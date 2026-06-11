# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_args_class_names.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_args_class_names.sql`
- Purpose: collects `android_view_dump.activity.view.class_name` args grouped by `package_name` and `version_code`, then emits a proto.
- Important symbols: `chrome_args_class_names_per_version`, `RepeatedField(args.string_value)`, optional `package_list` join keyed by `process.uid`.
- Dependencies/integration: joins `args`, `slice`, `thread_track`, `thread`, `process`, `package_list`; intended for Chrome Android view-dump analysis.
- Risks/study notes: package/version can be `NULL`; grouping is coarse and does not preserve per-slice provenance.
