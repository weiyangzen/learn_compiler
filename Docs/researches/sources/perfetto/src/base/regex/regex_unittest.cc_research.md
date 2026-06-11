# Research: sources/perfetto/src/base/regex/regex_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/regex/regex_unittest.cc`
- Purpose: typed correctness suite across all compiled backends plus wrapper-level API tests.
- Important symbols: `BackendTraits`, `RegexBackendTest`, `RegexTest`, `CopyableRegexTest`.
- Dependencies: backend headers, build flags, gTest typed tests.
- Integration role: enforces backend contract parity for matching, groups, shorthands, case-insensitive mode, caret semantics, offset search, iterator API, move/copy wrappers.
- Risks/coverage gaps: no explicit invalid-pattern tests and no concurrent-use tests, so backend exception/status behavior and thread-safety are not specified here.
- Study notes: wrapper tests validate that `CopyableRegex` recreates equivalent regex from stored pattern/settings instead of sharing impl.
