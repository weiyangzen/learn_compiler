# Research: sources/perfetto/src/trace_processor/plugins/ancestor/BUILD.gn

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/ancestor/BUILD.gn`
Builds generated table code from `tables.py`, the `ancestor` plugin source set, and unit tests. Dependency list shows this plugin is a static table-function plugin layered on storage, dataframe, tables, and core plugin registration. Study note: generated table code is a required part of the plugin’s ABI surface, not just an implementation detail.
