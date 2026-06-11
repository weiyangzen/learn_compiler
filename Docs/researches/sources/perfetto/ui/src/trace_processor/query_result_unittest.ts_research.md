# Research: sources/perfetto/ui/src/trace_processor/query_result_unittest.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/query_result_unittest.ts`
- Purpose: Exhaustive tests for result decoding, nullability/type checks, duplicate columns, multi-batch behavior, wait semantics, `decodeInt64Varint`, `unionTypes`, and `checkExtends`.
- Important symbols/config: Constructs real `protos.QueryResult` batches; validates both happy-path iteration and error cases.
- Dependencies/integration/risk: This is the behavioral spec for `query_result.ts`; changing serialization assumptions or type-lattice semantics will ripple through many assertions.
