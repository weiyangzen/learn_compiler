# Research: sources/perfetto/src/base/regex/regex_re2.h

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/regex/regex_re2.h`
- Purpose: header-only RE2 backend adapter.
- Important symbols: `RegexRe2::{Create, GlobalReplace, FullMatch, PartialMatch, SearchWithOffset}`, mutable cached `groups_`.
- Dependencies: RE2 and Abseil string_view type compatibility, `StatusOr`.
- Integration role: preferred non-Android high-performance backend when compiled in.
- Risks: like PCRE2/std backends here, mutable cached capture storage makes one regex instance non-obviously unsafe for concurrent group-producing calls.
- Study notes: `Create` disables RE2 logging and pre-sizes capture vector to `NumberOfCapturingGroups() + 1`.
