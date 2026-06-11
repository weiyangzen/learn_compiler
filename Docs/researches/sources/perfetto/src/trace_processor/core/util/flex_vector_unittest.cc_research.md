# Research: sources/perfetto/src/trace_processor/core/util/flex_vector_unittest.cc

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/util/flex_vector_unittest.cc`
Purpose: tests `FlexVector` API and growth behavior. It verifies default construction, push-back correctness, automatic capacity growth/minimum growth floor, large growth across many reallocations, support for multiple trivial types, iteration, `data()` access, and `resize` semantics.

Dependencies: `flex_vector.h` and gtest/gmock. Integration role: protects assumptions relied on by `BitVector`, dataframe storage, and interpreter helper buffers. Risks: tests do not validate uninitialized memory hazards directly, so callers still need discipline. Study notes: the tests confirm growth is at least 64 elements and capacity is not a tight fit.
