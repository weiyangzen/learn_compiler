# Research: sources/systemtap/testsuite/systemtap.base/partial-class-type-heap.cxx

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/partial-class-type-heap.cxx`
- Implementation half of a small C++ class used to test partial type knowledge.
- Important symbols: `Heap::header_size`, constructor, `allocate`, private `_memory`/`_size`.
- Integration role: works with the header and `partial-class-type-main.cxx` to test probing across incomplete/partial class declarations.
- Study note: `allocate` returns `_memory + header_size()` without bounds checks; runtime safety is not the point.
