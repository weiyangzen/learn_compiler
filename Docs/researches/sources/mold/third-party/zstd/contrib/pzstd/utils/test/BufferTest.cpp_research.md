# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/test/BufferTest.cpp

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/test/BufferTest.cpp`
- Purpose: sanity tests for `Buffer` ownership transfer and slicing behavior.
- Important symbols/deps: checks move semantics, shared ownership counts, `splitAt()`, `advance()`, and `subtract()`.
- Risks/study notes: the tests confirm moved-from `Buffer` objects still report the original range state under defaulted move semantics, which is slightly surprising and worth remembering when reading callers.
