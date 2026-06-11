# Research: sources/perfetto/src/trace_processor/containers/interval_tree.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/containers/interval_tree.h`
- Implements a centered interval tree for overlap queries, including special handling for instant intervals and instant queries.
- Important symbols: `Interval`, `IsOverlapping`, `IntervalTree`, nested `Node`, `FindOverlaps` overloads for `Id` and clipped `Interval`.
- Dependencies: `base::SmallVector`, STL containers/algorithms, Perfetto logging.
- Integration role: core indexed structure used by `IntervalIntersector` when overlaps are common and query count justifies a tree.
- Risks/study notes: constructor expects sorted intervals and does not sort/check them; node construction is recursive and copies left partitions, trading simplicity for build-time allocations.
