# Research: sources/perfetto/src/base/string_utils.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/string_utils.cc`
Core string helper implementation for Perfetto base: prefix/suffix tests, splitting/joining, ASCII-only case folding, locale-stable numeric formatting/parsing helpers, UTF-8 sanitization, Windows wide/UTF-8 conversion, bounded `SprintfTrunc`, and `FindLineWithOffset`. Key dependencies are `perfetto/ext/base/string_utils.h`, build flags, logging/check macros, and libc/Win32 APIs; integration role is “leaf utility” reused by parsing, diagnostics, path/socket helpers, and test infra. Main risks/study points: locale-sensitive behavior is explicitly avoided only in some paths (`StrToD`, manual case mapping), `SplitString` drops empty tokens, `CheckAsciiAndRemoveInvalidUTF8` returns `true` only for pure ASCII and otherwise rewrites `output`, and Win32 conversions reject empty input.
