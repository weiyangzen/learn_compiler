# Research: sources/perfetto/src/trace_processor/containers/interval_intersector_unittest.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/containers/interval_intersector_unittest.cc`
- Tests all three intersector modes and instant/range overlap edge cases.
- Important coverage: empty input, single/multiple overlaps, instant intervals, instant queries, and generic overlap semantics.
- Dependencies: intersector header, gtest/gmock.
- Integration role: regression suite ensuring mode-specific behavior matches the shared overlap contract.
- Risks/study notes: tests assume input ordering appropriate for binary-search mode; they validate behavior but not misuse detection.
