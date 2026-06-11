# Research: sources/systemtap/testsuite/systemtap.base/partial-class-type-main.cxx

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/partial-class-type-main.cxx`
- Main TU for the partial-class-type fixture.
- Important symbols: helper `size(int)` calling `Heap::header_size()`, and `main`.
- Integration role: tests using a class’s static method without constructing the full object in this TU.
- No notable risks.
