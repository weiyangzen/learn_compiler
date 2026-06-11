# Research: sources/perfetto/src/base/string_view_unittest.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/string_view_unittest.cc`
Tests `StringView` comparison, hashing, case-insensitive helpers, `find/rfind`, `substr`, prefix/suffix checks, and ordering operators. The large hash-collision test shows `Hash()` is expected to be strong enough for dense unordered containers, which matters for ABI-visible behavior if hash changes. Risk/study notes: tests rely on zero-length views over invalid pointers being safe, and they define exact semantics for empty-string searches to match `std::string`.
