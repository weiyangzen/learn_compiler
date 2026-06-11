# Research: sources/perfetto/src/trace_processor/util/clock_synchronizer.cc

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/clock_synchronizer.cc`
- Purpose: core implementation for cross-clock timestamp synchronization via snapshots, graph pathfinding, monotonicity checks, and small-path caching.
- Important symbols: `ClockId::ToString`, `ClockSynchronizer::AddSnapshot`, `ConvertSlowpath`, `FindPath`, `GetClock`; snapshot hashes and per-domain snapshot vectors drive conversion.
- Dependencies/integration: relies on `TraceTimeState`, `ClockSynchronizerListener`, flat hash/Murmur hash, ordered graph structures, and builtin clock semantics.
- Risks/study notes: non-monotonic non-trace clocks are downgraded to target-only by removing outgoing edges; conversion cache mutates incremental source domains via `ToNs`, so statefulness matters; BFS path length is capped at 4 hops.
