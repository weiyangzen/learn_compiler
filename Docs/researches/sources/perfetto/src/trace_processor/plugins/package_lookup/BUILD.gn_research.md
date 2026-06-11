# Research: sources/perfetto/src/trace_processor/plugins/package_lookup/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/package_lookup/BUILD.gn`
Build file for package lookup plugin. Links containers, dataframe specs, storage, generated tables, SQLite, and plugin infrastructure. Integration role: provides UID-to-display-name resolution function backed by package tables and hardcoded Android UID mappings. Study note: depends on tables and storage because it scans `package_list`.
