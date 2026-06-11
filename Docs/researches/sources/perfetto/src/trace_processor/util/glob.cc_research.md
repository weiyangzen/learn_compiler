# Research: sources/perfetto/src/trace_processor/util/glob.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/glob.cc`
Purpose: implements SQLite-compatible lightweight glob matching with preprocessing of `*`-separated segments. Important logic includes pattern tokenization in `GlobMatcher` constructor, anchor handling in `Matches`, slow-path character-class and `?` handling in `StartsWithSlow`, and helpers `ExtractCharacterClass`/`MatchesCharacterClass`. Dependencies are `base::StringView`, string utils, and logging; integration role is repeated pattern filtering over large trace string sets. Risks/study notes: `Find` slow path scans from `0` instead of `start`, so character-class/`?` patterns ignore the caller’s starting offset; behavior around malformed character classes is intentionally permissive/empty.
