# Research: sources/perfetto/src/trace_processor/importers/common/event_tracker.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/event_tracker.cc`
Purpose: records counter events and resolves thread-scoped process counters into final process or fallback thread tracks at flush time.

Important symbols/configuration:
- `PushCounter` inserts into `counter_table`, with optional immediate arg attachment.
- `PushProcessCounterForThread` stores unresolved counter rows plus `utid` and semantic counter kind.
- `FlushPendingEvents` resolves `utid -> upid` and interns the right track blueprint/dimensions depending on counter variant (`OomScoreAdj`, `MmEvent`, `RssStat`, `JsonCounter`, `DmabufRssStat`).

Dependencies/integration:
- Uses `TrackTracker`, `tracks::*Blueprint`, `ArgsTracker`, thread table, and storage counter table.
- Relies on process/thread association being available by end-of-trace.

Risks/study notes:
- Pending counters are inserted with `kInvalidTrackId`; forgetting to flush would leave broken rows.
- If thread-to-process resolution never happens, data is preserved on fallback thread tracks rather than dropped.
- Track choice depends on `std::variant` index ordering.
