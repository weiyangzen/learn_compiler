# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/export/BUILD.gn

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/export/BUILD.gn`
Purpose: GN manifest for export helpers.

Important symbols/configuration: source set `export` is empty by default; if `!build_with_chromium`, adds `to_firefox_profile.sql` and `to_svg.sql` because Chromium builds omit SQLite JSON functions.

Dependencies: `perfetto_sql.gni`, GN arg `build_with_chromium`.

Integration role: build-time gating around JSON-dependent SQL features.

Risks/study notes: consumers in Chromium builds should not expect these SQL modules to exist.
