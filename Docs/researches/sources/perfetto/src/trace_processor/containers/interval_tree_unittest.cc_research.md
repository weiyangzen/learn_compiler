# Research: sources/perfetto/src/trace_processor/containers/interval_tree_unittest.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/containers/interval_tree_unittest.cc`
- Validates interval tree query semantics, especially around endpoint and instant-interval behavior.
- Important coverage: no-overlap cases, identical intervals, centered overlaps, instant query rules, instant intervals touching query bounds, and a randomized-ish stress case.
- Dependencies: interval tree header, gtest/gmock.
- Integration role: defines the intended overlap semantics used elsewhere in trace processor.
- Risks/study notes: endpoint behavior is asymmetric by design (`[start,end)` for non-instant queries), and the tests make that contract explicit.
