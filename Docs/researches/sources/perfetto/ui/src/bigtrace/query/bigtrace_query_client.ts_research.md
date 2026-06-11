# Research: sources/perfetto/ui/src/bigtrace/query/bigtrace_query_client.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/bigtrace_query_client.ts`
HTTP client for the BigTrace backend execution/history API. Key symbols are `BigtraceQueryClient`, `QueryCancelledError`, `QueryNotFoundError`, `fetchResults()`, `executeSync()`, `executeAsync()`, and `parseQueryResponse()`; requests always use CORS plus included credentials and surface backend `detail` strings when present. Integration is central across runner/history/settings; major risks are endpoint string trust, string-only row decoding conventions (`'NULL'` sentinel), and generic JSON casting without schema validation.
