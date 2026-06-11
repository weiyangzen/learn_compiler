# Research: sources/perfetto/ui/src/components/widgets/query_history_unittest.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/query_history_unittest.ts`
- Purpose: verifies `HistoryStorage` behavior for insertion order, reruns, starring, max-unstarred eviction, removal, and persistence.
- Key symbols: direct mutation of `queryHistoryStorage.data`, `maxItems`, and localStorage assertions.
- Integration: regression coverage for singleton storage rules that the UI relies on.
- Risks / study notes: tests mutate global singleton state and restore `maxItems` manually; coverage does not exercise malformed localStorage JSON or schema-repair behavior.
