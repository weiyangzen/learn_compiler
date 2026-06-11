# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_builder_utils_unittest.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_builder_utils_unittest.ts`
- Purpose: tests query-builder utility behavior around errors, warnings, query detection, and hashing.
- Important symbols/configuration: `createMockNode`, `createMockQueryResponse`, direct construction of `SqlSourceNode`, `Trace` stubs, protobuf-based hash fixtures.
- Dependencies: utility exports, `Query`/`QueryNode`/`NodeType`, `QueryResponse`, `SqlSourceNode`, `Trace`, protobufs.
- Integration role: verifies warning precedence, SQL-source warning rules, `isAQuery()` type guard behavior, and hash stability/change sensitivity.
- Risks/gaps: no tests for `getStructuredQueries()` DFS ordering or `buildEmbeddedQueryTree()` / `inlineMultiInputRefs()`, which are some of the more structurally sensitive utilities.
- Study notes: tests distinguish validation/query errors from warnings, and confirm `hashNodeQuery()` changes when table names, select columns, limits, or nested query shape changes.
