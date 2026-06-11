# Research: sources/perfetto/include/perfetto/ext/base/circular_queue.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/circular_queue.h`
- Header-only ring-buffer queue supporting push-back, pop-front, random access, sorting-compatible iterators, insertion before/after iterators, growth/shrink, and move/copy semantics. It uses monotonic 64-bit logical indices plus power-of-two capacity for cheap wraparound.
- Integration role is a cache-friendly queue/container. Risks: iterator invalidation on mutation, manual placement new/destruction logic, and debug-only generation checks mean correctness relies on strict internal invariants.
