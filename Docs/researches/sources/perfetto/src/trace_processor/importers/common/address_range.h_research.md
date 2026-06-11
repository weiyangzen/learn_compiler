# Research: sources/perfetto/src/trace_processor/importers/common/address_range.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/address_range.h`
Purpose: provides core address interval utilities: immutable `AddressRange`, merge/splice-oriented `AddressSet`, and non-overlapping `AddressRangeMap<Value>`.

Important symbols/configuration:
- `AddressRange` uses half-open `[start, end)` semantics and supports `Contains`, `IntersectWith`, `Overlaps`, hashing.
- `CompareByEnd` sorts ranges by `end()` and enables heterogeneous lookup by raw address.
- `AddressSet::Add/Remove` maintain non-overlapping, non-contiguous ranges.
- `AddressRangeMap` supports strict `Emplace`, containment lookup, overlap iteration, trimming insertion, and destructive overlap replacement.

Dependencies/integration:
- Pure utility header with only STL and Perfetto logging/hash helpers.
- Likely reused by mapping, symbolization, and memory-region importers.

Risks/study notes:
- `FromStartAndSize(start, size)` can overflow `start + size`; no explicit guard beyond constructor ordering.
- Comparator-by-end is subtle: lookup algorithms rely on invariants and `upper_bound` semantics.
- `TrimOverlapsAndEmplace` and `DeleteOverlapsAndEmplace` are the highest-risk logic; they mutate ordered containers while preserving ordering and value associations.
