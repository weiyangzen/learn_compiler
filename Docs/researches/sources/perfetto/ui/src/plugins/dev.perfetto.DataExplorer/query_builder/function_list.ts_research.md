# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/function_list.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/function_list.ts`
- Purpose: searchable, tag-filterable Mithril UI for browsing SQL functions from `SqlModules`.
- Important symbols/configuration: `FunctionWithModule`, `FunctionListAttrs`, `MatchType`, `SearchBar`, `FunctionCard`, and `FunctionList` with internal `selectedTags`.
- Dependencies/integration: uses `SqlModules`/`SqlModule`/`SqlFunction`, `FuzzyFinder`, `CardStack`, `Chip`, `EmptyState`, `markdown-it`, and CSS classes from the paired SCSS.
- Behavior: excludes private functions (`_` prefix), filters functions by ANDed module tags, searches in three passes (fuzzy name, exact description substring, exact argument-name substring), and marks the origin of non-name matches with chips.
- Risks: markdown descriptions are rendered via `m.trust(md.render(...))`; safety depends on source descriptions being trusted or markdown-it defaults being acceptable. Search precedence is name > description > arg name, so lower-priority matches are suppressed once a function matched earlier.
- Study notes: package/module display suppresses `prelude.*` namespace noise by hiding modules whose first include-key segment is `prelude`.
