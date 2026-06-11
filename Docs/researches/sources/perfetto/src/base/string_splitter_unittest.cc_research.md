# Research: sources/perfetto/src/base/string_splitter_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/string_splitter_unittest.cc`
- Purpose: exhaustive behavior tests for string/buffer splitting, NUL delimiters, nesting, and empty-token mode.
- Important symbols: `StringSplitterTest` cases `StdString`, `CString`, `SplitOnNUL`, `NestedUsage`, `EmptyTokens`.
- Dependencies: gTest/gMock, vectors.
- Integration role: effectively serves as the detailed spec for edge cases like embedded NULs, trailing delimiters, repeated empty `Next()` calls, and nested tokenization.
- Risks/coverage gaps: no fuzzing or non-ASCII-specific tests, but edge-case surface is broad.
- Study notes: nested usage demonstrates three-level tokenization (`\n`, then space, then comma), confirming splitter can safely operate on tokens already NUL-separated by an outer splitter.
