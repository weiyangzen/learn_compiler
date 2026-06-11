# Research: sources/perfetto/src/trace_processor/plugins/graph_scan/graph_scan.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/graph_scan/graph_scan.cc`
Implements two SQLite intrinsics: `__intrinsic_graph_scan` and `__intrinsic_graph_aggregating_scan`. Core helpers (`InitToOutputAndStepTable`, `SqliteToOutputAndStepTable`, `PrepareStatement`) convert between row-dataframe inputs, runtime SQLite queries over `__intrinsic_table_ptr($var)`, and iterative propagation along `perfetto_sql::Graph` edges. `GraphAggregatingScanner` computes node depths with an explicit DFS state machine, allocates one `AdhocDataframeBuilder` per depth, and pushes aggregates downward from deepest nodes upward. Dependencies include `PerfettoSqlConnection`, graph/row-dataframe/value intrinsic types, SQLite bind/column APIs, `StringPool`, and dataframe builders. Integration role: provides reusable graph dynamic-programming primitives to SQL macros or stdlib code. Risks/study notes: cycle handling is not explicit, so correctness appears to assume DAG-like graphs; SQL shape must exactly match init columns, and blobs are rejected.
