# Research: sources/perfetto/src/base/http/sha1_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/http/sha1_unittest.cc`
- Purpose: validates SHA-1 implementation against standard known-answer vectors.
- Important symbols: single `SHA1Test.Hash`.
- Dependencies: gTest/gMock and `ElementsAreArray`.
- Integration role: regression guard for empty string, short input, long canonical vector, and 1,000,000-byte input.
- Risks/coverage gaps: no incremental-update API tests because only one-shot public API is exposed here.
- Study notes: vectors match standard SHA-1 examples, so this file is the main correctness evidence for `sha1.cc`.
