# Research: sources/perfetto/src/trace_processor/plugins/stdlib_docs/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/stdlib_docs/BUILD.gn`
Build file for stdlib documentation plugin support. It generates tables from `tables.py` and links dataframe/plugin infrastructure, storage/types, JSON serialization, SQL module doc parsing, and stdlib utilities. Integration role: packages documentation extraction/serving machinery for the SQL standard library. Study note: only the build/config surface is visible here; actual runtime behavior depends on unseen `stdlib_docs.cc/.h` and generated table definitions.
