# Research: sources/perfetto/src/base/scoped_file_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/scoped_file_unittest.cc`
- Purpose: RAII wrapper tests for `ScopedFile`, `ScopedFstream`, and `ScopedDir`.
- Important symbols: helpers `OpenDevNull`, `MakeSecondFileDescriptor`; tests for reset, release, move ctor/assignment, fatal-on-double-close.
- Dependencies: platform file APIs, build flags, gTest death tests.
- Integration role: documents ownership transfer semantics and the invariant that RAII close failures are treated as serious bugs.
- Risks/coverage gaps: Windows cannot safely test double-close; stream-close verification is indirect.
- Study notes: `TEST_INVALID_CLOSE` is only enabled on non-Windows because invalid-handle close is harsher there.
