# Research: sources/perfetto/src/trace_processor/importers/common/event_tracker.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/event_tracker.h`
Purpose: public API for pushing counters and deferring process-track resolution when only thread context is known.

Important symbols/configuration:
- Defines semantic marker structs for process counters and a `std::variant` alias `ProcessCounterForThread`.
- `SetArgsCallback` allows ad hoc arg injection on new counter rows.
- Maintains `pending_upid_resolution_counter_` until `FlushPendingEvents()`.

Dependencies/integration:
- Minimal wrapper around storage and track-resolution infrastructure; context wiring happens in `.cc`.

Risks/study notes:
- Header documents only counters despite class comment mentioning sched events/instants; visible implementation is counter-focused.
- Deferred-resolution behavior means consumers must respect end-of-trace flush semantics.
