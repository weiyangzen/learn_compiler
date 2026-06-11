# Research: sources/perfetto/src/trace_processor/plugins/graph_traversal/graph_traversal.h

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/graph_traversal/graph_traversal.h`
Declares `graph_traversal::RegisterPlugin()` and briefly documents the two intrinsic traversal functions. Integration role: plugin bootstrap API only. Study note: comment still says “scalar function” even though implementation returns table pointers/dataframes via aggregate-function plumbing.
