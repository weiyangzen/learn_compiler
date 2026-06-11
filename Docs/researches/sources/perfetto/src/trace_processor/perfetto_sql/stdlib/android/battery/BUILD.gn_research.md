# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/battery/BUILD.gn

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/battery/BUILD.gn`
Purpose: manifest for battery submodule SQL. Important config: sources `charging_states.sql`, `doze.sql`. Integration role: groups battery-related derived tables under Android stdlib. Risks/study notes: top-level `android/battery.sql` is separate from this source set, so battery functionality is split between direct android sources and this submodule.
