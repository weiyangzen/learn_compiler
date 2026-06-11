# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/dynamic_tables/connected_flow_data.json

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/dynamic_tables/connected_flow_data.json`
Purpose: synthetic JSON trace for dynamic flow-table tests.

- Contains Chrome trace-event format with metadata plus `ipc` slices using `bind_id`, `flow_in`, and `flow_out`.
- Models three patterns:
  - Simple direct flow (`0x401`).
  - One-to-many fanout (`0x403`).
  - Multi-hop chain with an embedded secondary flow (`0x402` plus `0x404`).
- Important fields are `pid`, `tid`, `ts`, `dur`, `name`, and flow markers; all slices live in one process with different threads.
- Integration role: input fixture for SQL functions that traverse directly connected, following, and preceding flows.
- Risks: semantics depend on trace-event importer preserving flow edges from `bind_id` and flags exactly.
- Study note: names like `Flow1_Slice1a`/`1b` and `Flow2_Slice2a` intentionally distinguish branching from chained continuation.
