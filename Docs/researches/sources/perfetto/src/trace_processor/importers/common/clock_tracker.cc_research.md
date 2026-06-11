# Research: sources/perfetto/src/trace_processor/importers/common/clock_tracker.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/clock_tracker.cc`
Purpose: wraps `ClockSynchronizer` with trace-time semantics, context ownership, remote offsets, and import-log/stat recording.

Important symbols/configuration:
- `AddSnapshot` has distinct primary vs non-primary behavior: non-primary traces switch from shared synchronizer to their own on first local snapshot.
- `SetGlobalClock` freezes trace-time clock choice once conversions have occurred, and writes metadata.
- `AddDeferredIdentitySync`/`FlushDeferredIdentitySync` support late injection of a zero-offset edge.
- `SetRemoteClockOffset` and timezone getters/setters update shared trace-time state.
- `ClockSynchronizerListenerImpl` increments stats and records detailed conversion errors into import logs with structured args.

Dependencies/integration:
- Uses `TraceProcessorContext` subsystems: `trace_time_state`, `import_logs_tracker`, `stats_tracker`, `metadata_tracker`, and storage-backed string interning.
- Depends on lower-level `ClockSynchronizer` for graph/path conversion.

Risks/study notes:
- Multi-trace behavior is subtle: conversions performed before a non-primary trace switches to its own sync are explicitly tracked and can trigger analysis errors.
- `SetGlobalClock` ownership check prevents one trace file from overriding another’s chosen trace-time clock.
- Deferred identity sync mutates the sync graph on first conversion, so behavior depends on call order.
