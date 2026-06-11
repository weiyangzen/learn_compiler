# Research: sources/perfetto/src/base/small_vector_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/small_vector_unittest.cc`
- Purpose: behavioral tests for inline-storage vector semantics with move/copy-sensitive element type.
- Important symbols: `Obj` tracking construction/move/copy state, parameterized tests across sizes.
- Dependencies: `small_vector.h`, gTest parameterization.
- Integration role: specifies inline-capacity behavior, heap growth, move/copy constructors and assignments, and instance lifetime accounting.
- Risks/coverage gaps: no exception-safety tests; relies on global `g_instances`.
- Study notes: tests distinguish inline-capacity-preserving moves from heap-backed moves by checking `moved_into` flags and data pointers.
