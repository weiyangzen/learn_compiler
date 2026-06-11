# Research: sources/perfetto/src/base/bits_unittest.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/bits_unittest.cc`
- Purpose: validates bit utility helpers from `perfetto/ext/base/bits.h`.
- Important symbols: tests for `CountLeadZeros`, `CountTrailZeros`, and `AllBitsSet` across signed and unsigned widths.
- Dependencies/integration/risks/study notes: implementation is not shown, so this file mainly exposes expected edge semantics: zero input returns full bit width, and `AllBitsSet` treats signed `-1` as all bits set.
