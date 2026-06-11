# Research: sources/perfetto/src/base/regex/regex_std.h

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/regex/regex_std.h`
- Purpose: header-only std::regex backend adapter using ECMAScript syntax.
- Important symbols: `RegexStd::{Create, GlobalReplace, FullMatch, PartialMatch, SearchWithOffset}`, mutable `std::cmatch match_data_`, `FillGroups`.
- Dependencies: `<regex>`, `StatusOr`.
- Integration role: fallback backend and explicit opt-out path via `PERFETTO_REGEX_FORCE_STD`.
- Risks: `Create` does not catch `std::regex_error`, so invalid patterns may throw unless handled elsewhere; mutable `match_data_` also implies shared-instance thread unsafety.
- Study notes: ECMAScript mode is chosen specifically to support Perl-style shorthands like `\d`, `\w`, `\s`.
