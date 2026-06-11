# Research: sources/perfetto/ui/src/trace_processor/query_utils.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/query_utils.ts`
- Purpose: Provides SQL-safe escaping helpers for literal queries, case-insensitive search globs, regex patterns, and glob patterns.
- Important symbols/config: Internal `escape` with `EscapeFlag.CaseInsensitive` and `EscapeFlag.MatchAny`; exported `escapeQuery`, `escapeSearchQuery`, `escapeRegexQuery`, `escapeGlob`.
- Dependencies/integration/risk: SQLite-specific escaping rules are encoded directly; these helpers deliberately treat search as glob-like pattern building, not parameterized SQL.
