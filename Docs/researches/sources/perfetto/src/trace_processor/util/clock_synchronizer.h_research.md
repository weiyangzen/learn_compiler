# Research: sources/perfetto/src/trace_processor/util/clock_synchronizer.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/clock_synchronizer.h`
- Purpose: declares the clock sync model, data types, listener interface, and conversion API.
- Important symbols: `ClockId`, `Clock`, `ClockTimestamp`, `ClockSyncErrorType`, `TraceTimeState`, `ClockSynchronizerListener`, `ClockSynchronizer`; internal structs `ClockPath`, `ClockSnapshots`, `ClockDomain`, `CachedClockPath`.
- Dependencies/integration: pulls in builtin clock proto definitions and multiple Perfetto utility containers; forms the main timestamp-domain conversion engine for trace processing.
- Risks/study notes: sequence clocks are identified by raw IDs `[64,128)` and must be converted to globalized `ClockId`s before snapshot insertion; cache is fixed-size and randomized on eviction.
