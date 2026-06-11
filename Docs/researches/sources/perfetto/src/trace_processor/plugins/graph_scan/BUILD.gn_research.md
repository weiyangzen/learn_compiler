# Research: sources/perfetto/src/trace_processor/plugins/graph_scan/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/graph_scan/BUILD.gn`
Build target for the graph scan plugin. It asserts SQLite-enabled trace processor builds, compiles `graph_scan.cc/.h`, and links against dataframe, plugin, Perfetto SQL engine/parser, SQLite bindings, storage, and intrinsic type support. Integration role: packages both traversal-style scan and aggregating scan intrinsics into the plugin system. Study note: dependency on parser/function utilities suggests SQL rewriting or intrinsic-table plumbing is central to the implementation.
