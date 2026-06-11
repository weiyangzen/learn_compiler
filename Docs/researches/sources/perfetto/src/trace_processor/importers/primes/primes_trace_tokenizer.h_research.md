# Research: sources/perfetto/src/trace_processor/importers/primes/primes_trace_tokenizer.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/primes/primes_trace_tokenizer.h`
- Purpose: declares whole-trace tokenizer for Primes.
- Key state: buffered reader, `TraceProcessorContext*`, trace-file clock id, and sorter stream.
- Integration role: chunked reader front-end feeding `PrimesTraceParser`.
- Study notes: comment makes design explicit: tokenize by buffering full proto then emit contained `TraceEdge` submessages.
