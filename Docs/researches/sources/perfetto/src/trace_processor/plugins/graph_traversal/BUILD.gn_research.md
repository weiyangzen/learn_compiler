# Research: sources/perfetto/src/trace_processor/plugins/graph_traversal/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/graph_traversal/BUILD.gn`
Build definition for graph traversal plugin plus generated table target from `tables.py`. Links against generated tables, dataframe/core plugin infrastructure, Perfetto SQL engine, graph intrinsic types, SQLite, storage, and types. Integration role: packages DFS/BFS graph-to-table intrinsics. Study note: table generation is required because traversal returns a structured tree table rather than scalar arrays.
