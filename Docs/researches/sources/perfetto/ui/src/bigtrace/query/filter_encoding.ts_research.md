# Research: sources/perfetto/ui/src/bigtrace/query/filter_encoding.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/filter_encoding.ts`
Defines the canonical JSON wire encoding for `DataGrid` filters sent to `:fetch_results`. `encodeFilters()` sorts object keys and stringifies non-string primitives to preserve equality semantics and int64 safety. This function is correctness-critical because both HTTP encoding and client-side filter change detection depend on byte-stable output.
