# Research: sources/perfetto/include/perfetto/ext/base/small_set.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/small_set.h`
Purpose: tiny fixed-capacity set optimized for very small cardinalities. Important symbols: `SmallSet<DataType, Size>` with `Add`, `Contains`, iteration, and `static_assert(Size < 16)`. Integration role: avoids heap allocation and hashing for tiny membership sets. Risk/study: lookup is linear and insertion fails once capacity is reached, so callers must handle false from `Add`.
