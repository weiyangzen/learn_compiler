# Research: sources/mold/third-party/tbb/test/common/utils_assert.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/utils_assert.h`
Custom fatal assertion support outside doctest’s regular control flow. `utils::ReportError` prints a call stack, reports the failed expression/message, flushes output, and aborts (or breaks into CRT debug on MSVC), while `ASSERT`/`ASSERT_CUSTOM` macros route failures here. Integration role is for harness invariants where continuing the test is unsafe; study note: unlike doctest `REQUIRE`, this is process-fatal.
