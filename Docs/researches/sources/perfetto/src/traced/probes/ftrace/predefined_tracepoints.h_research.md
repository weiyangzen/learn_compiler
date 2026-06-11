# Research: sources/perfetto/src/traced/probes/ftrace/predefined_tracepoints.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/predefined_tracepoints.h`
Purpose: declares APIs for retrieving full predefined tracepoint maps and runtime-accessible subsets. Dependencies are minimal: `ProtoTranslationTable` for discovered event groups and `Tracefs` for runtime capability checks.

Integration role: public surface for category expansion within ftrace setup paths. Study note: returning full `std::map<std::string, base::FlatSet<GroupAndName>>` keeps the API data-oriented and easy to snapshot in tests.
