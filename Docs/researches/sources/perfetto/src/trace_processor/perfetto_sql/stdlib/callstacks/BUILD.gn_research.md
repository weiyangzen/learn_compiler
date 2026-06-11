# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/callstacks/BUILD.gn

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/callstacks/BUILD.gn`
Purpose: declares the shared callstacks stdlib package. Important configuration: source set `callstacks` containing `stack_profile.sql` and `symbolize.sql`. Dependencies: `perfetto_sql.gni`. Integration role: central packaging point for reusable callstack expansion and symbolization logic consumed by other modules. Risks/study notes: downstream modules depend on this being included to access the macros defined in `stack_profile.sql`.
