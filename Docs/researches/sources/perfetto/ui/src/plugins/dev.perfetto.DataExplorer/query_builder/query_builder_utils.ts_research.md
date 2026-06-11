# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_builder_utils.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_builder_utils.ts`
- Purpose: utility layer for error/warning derivation, structured-query graph extraction, query hashing, and conversion from flat query lists to embedded trees.
- Important symbols: `findErrors`; `findWarnings`; `getStructuredQueries`; `queryToRun`; `hashNodeQuery`; `isAQuery`; `buildEmbeddedQueryTree`; `inlineQueryRefs`; `inlineMultiInputRefs`.
- Dependencies: `protos`, `QueryResponse`, bigint-safe JSON stringify helper, `Query`/`QueryNode`, `SqlSourceNode`.
- Integration role: centralizes validation/error UX, produces dependency-ordered structured queries for execution, and prepares fully embedded trees for APIs that cannot resolve shared-query IDs externally.
- Risks: `inlineMultiInputRefs()` is a manual whitelist that must be updated whenever new multi-input proto fields are added; cycle handling returns early and leaves already-visited refs as-is rather than throwing; `getStructuredQueries()` depends on `validate()` and `getStructuredQuery()` side effects being stable.
- Study notes: `findWarnings()` enforces a strict SQL-source rule that only `INCLUDE PERFETTO MODULE ...;` may precede the final statement; `hashNodeQuery()` uses full proto JSON as a deterministic change fingerprint.
