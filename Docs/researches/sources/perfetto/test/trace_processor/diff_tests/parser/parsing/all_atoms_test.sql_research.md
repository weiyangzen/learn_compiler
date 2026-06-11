# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/all_atoms_test.sql

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/all_atoms_test.sql`
Query helper for statsd atom tests. It joins `track`, `slice`, and `args` and filters to track name `"Statsd Atoms"`, returning slice name plus argument key/display value. Integration role is generic validation of atom decoding across known and OEM atom sets. Risk is low, but it assumes atom import materializes slices on a specific track name and uses `display_value` rather than typed columns.
