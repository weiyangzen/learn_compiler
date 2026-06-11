# Research: sources/perfetto/src/trace_processor/importers/primes/primes_trace_parser.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/primes/primes_trace_parser.h`
- Purpose: declares Primes sorter sink and its executor-edge bookkeeping.
- Key API/state: `Parse` entrypoint plus private handlers; stores `edge_to_executor_map_` and interned arg keys for error reporting.
- Integration role: companion to tokenizer, consuming one `TraceEdge` blob at a time.
- Study notes: header exposes that parser is stateful across edges, not stateless per message.
