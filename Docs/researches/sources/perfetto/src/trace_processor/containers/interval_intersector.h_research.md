# Research: sources/perfetto/src/trace_processor/containers/interval_intersector.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/containers/interval_intersector.h`
- Provides a strategy wrapper for overlap queries over intervals, switching between interval tree, binary search, and linear scan modes.
- Important symbols: `IntervalIntersector::Mode`, constructor, templated `FindOverlaps`, `DecideMode`.
- Dependencies: `IntervalTree`, STL algorithms/type traits, Perfetto logging.
- Integration role: policy layer that picks the cheapest intersection mechanism for caller workload characteristics.
- Risks/study notes: `kBinarySearch` assumes non-overlapping intervals; constructor does not verify that precondition; output can be either `Id` or clipped `Interval` depending on template parameter, so callers must pick the right type.
