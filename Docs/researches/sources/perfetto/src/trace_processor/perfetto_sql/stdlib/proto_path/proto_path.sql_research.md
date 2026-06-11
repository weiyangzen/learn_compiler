# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/proto_path/proto_path.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/proto_path/proto_path.sql`
- Purpose: convert `experimental_proto_path` rows into stack-encoded `BYTES`. Symbols: `_proto_path_to_frame` and `_proto_path_to_stack`, using `cat_stacks`, `extract_arg`, and recursive CTE traversal via `parent_id`. Integration: utility for proto-path inspection/visualization. Risk/study note: the recursive CTE calls `experimental_proto_path_to_frame(...)` while the file defines `_proto_path_to_frame(...)`; unless another symbol exists, that naming mismatch is a likely sharp edge.
