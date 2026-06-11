# Research: sources/perfetto/ui/src/trace_processor/query_result.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/query_result.ts`
- Purpose: Implements streaming query-result decoding, typed iteration, type compatibility lattice, query error propagation, and helper conversions to `time`/`duration`.
- Important symbols/config: SQL sentinel types `NUM`, `LONG`, `STR`, nullable and `UNKNOWN`; `checkExtends`, `unionTypes`, `decodeInt64Varint`; `QueryResult`, `WritableQueryResult`, `QueryResultImpl`, `ResultBatch`, `RowIteratorImpl`, `WaitableQueryResultImpl`, `createQueryResult`.
- Dependencies/integration/risk: Deeply tied to trace processor protobuf batch layout and `protobufjs`. Risks include in-memory accumulation of all batches, iterator/runtime type mismatches throwing late, dual numeric decoding path (`number` vs `bigint`), and special handling of duplicate column names.
