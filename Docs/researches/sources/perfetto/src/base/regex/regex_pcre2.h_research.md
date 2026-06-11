# Research: sources/perfetto/src/base/regex/regex_pcre2.h

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/regex/regex_pcre2.h`
- Purpose: header-only PCRE2 backend implementing the `Regex` backend contract.
- Important symbols: RAII deleters, `ScopedPcre2Code`, `ScopedPcre2MatchData`, `RegexPcre2::{Create, GlobalReplace, FullMatch, PartialMatch, SearchWithOffset}`, `FillGroups`.
- Dependencies: PCRE2 C API, `StatusOr`, unique_ptr.
- Integration role: optional Android-oriented backend with JIT compile attempt and richer regex engine than std/RE2 in some cases.
- Risks: `match_data_` is mutable shared state on the regex object, so concurrent matching on the same `RegexPcre2` instance is not thread-safe from visible code; failed substitutions fall back to returning original input string.
- Study notes: `Create` treats JIT failure as non-fatal; `FillGroups` inserts empty `string_view` for unmatched optional captures.
