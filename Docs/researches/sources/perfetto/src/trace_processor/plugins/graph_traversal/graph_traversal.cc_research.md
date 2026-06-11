# Research: sources/perfetto/src/trace_processor/plugins/graph_traversal/graph_traversal.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/graph_traversal/graph_traversal.cc`
Implements `__intrinsic_dfs` and `__intrinsic_bfs` as SQLite aggregate functions returning a generated `TreeTable` dataframe. `Dfs` uses an explicit stack of `{id,parent_id}` and reverse child iteration to preserve intuitive order; `Bfs` uses `base::CircularQueue` and marks nodes visited on enqueue. Dependencies include `perfetto_sql::Graph`, `IntArray`, generated `TreeTable`, dataframe module glue, SQLite aggregate bindings, and `StringPool`. Integration role: low-level traversal primitive for SQL macros that need reachability with parent linkage. Risks/study notes: `visited` size is based on max start id or graph size, so out-of-range children would index `visited[n]` unsafely if graph data is malformed; both functions intentionally return empty tables rather than errors for null graph/start arrays.
