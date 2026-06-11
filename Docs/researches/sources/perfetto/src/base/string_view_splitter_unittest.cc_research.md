# Research: sources/perfetto/src/base/string_view_splitter_unittest.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/string_view_splitter_unittest.cc`
Behavioral test matrix for `StringViewSplitter`, covering empty input, repeated delimiters, embedded NULs, NUL delimiter splitting, nested splitting, and explicit empty-token mode. Integration value is strong because it documents that `StringViewSplitter` treats `StringView` as length-aware binary-safe data, not C strings. Study point: default mode deliberately suppresses empty tokens even for NUL-delimited buffers, while `ALLOW_EMPTY_TOKENS` preserves interior empties only where iteration reaches them.
