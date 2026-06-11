# Research: sources/perfetto/protos/perfetto/trace/remote_clock_sync.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/remote_clock_sync.proto`
Purpose: records clock-alignment measurements between machines. Important symbols: `RemoteClockSync`, nested `SyncedClocks` with paired `ClockSnapshot` values for client and host. Dependency: imports `clock_snapshot.proto`. Integration role: `TracePacket.remote_clock_sync`. Risks/study: comments imply a multi-packet round-trip protocol; consumers should understand these are synchronization observations, not ordinary event timestamps.
