# Research: sources/perfetto/src/base/string_utils_unittest.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/string_utils_unittest.cc`
Exhaustive gTest coverage for string utility contracts, including numeric parsing edge cases, hex formatting, whitespace trimming, substring helpers, UTF-8 filtering, `SprintfTrunc`, `StackString`, and `FindLineWithOffset`. It validates cross-platform expectations rather than implementation internals, so it is the best guide for intended semantics such as accepting negative text for unsigned parses, dropping empty split fields, and treating newline offsets as invalid in `FindLineWithOffset`. Risk/study note: `StringViewToDouble` tests are intentionally disabled due to Clang `from_chars(double)` support gaps, signaling portability pressure in future parser changes.
