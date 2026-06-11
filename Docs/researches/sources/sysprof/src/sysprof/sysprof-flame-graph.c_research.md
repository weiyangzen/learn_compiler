# Research: sources/sysprof/src/sysprof/sysprof-flame-graph.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-flame-graph.c`
Large custom widget rendering an interactive flame graph from a `SysprofCallgraph`. Core pieces are the packed `FlameRectangle` array, background generation worker (`generate_worker`) that linearizes tree nodes into rectangles, cached render node reuse, pointer hit-testing with `bsearch`, tooltip composition, click-to-re-root behavior, and async retrieval of node-specific utility traceables. Dependencies include callgraph internals (`sysprof-callgraph-private.h`, `SysprofCallgraphNode` fields), color/category helpers, custom animation support, Graphene/GSK/Pango, and a private timsort implementation. Integration role: high-performance visualization component for callgraph exploration. Risks: it depends on private callgraph structure layout, uses `G_MAXUINT16` compressed coordinates which can quantize wide graphs, background generation has no cancellation/versioning so older tasks could theoretically race newer state, and tooltip/sample math assumes nonzero root counts.
