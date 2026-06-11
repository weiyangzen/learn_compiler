# Research: sources/perfetto/ui/src/bigtrace/query/query_state.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/query_state.ts`
Single global scratch object carrying `initialQuery` between routes. It exists solely so home-page example buttons can prefill the query editor. Risk is minimal but it is intentionally ephemeral and not serialized.
