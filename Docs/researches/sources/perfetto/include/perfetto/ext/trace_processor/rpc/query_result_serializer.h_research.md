# Research: sources/perfetto/include/perfetto/ext/trace_processor/rpc/query_result_serializer.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/trace_processor/rpc/query_result_serializer.h`
Streaming serializer from query `Iterator` to batched `protos::pbzero::QueryResult`. Key knobs are `kDefaultBatchSplitThreshold`, `cells_per_batch_`, `batch_split_threshold_`, optional `t_start_`, and the two `Serialize` overloads. Integration role is low-memory RPC/HTTP result transport; risks are row-boundary batching rules, hidden `IteratorImpl` ownership, and slightly inexact byte-threshold enforcement by design.
