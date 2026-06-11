# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_sched_event_tracker.h

Source group: `group-007508-1ddf596208ba`
Grouped report: `Docs/researches/groups/group-007508-1ddf596208ba_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_sched_event_tracker.h`
Purpose: interface for the scheduler-event tracker used by ftrace import. It exposes normal and compact sched ingestion APIs and stores per-CPU scheduler reconstruction state.

Important symbols/configuration:
- `GetOrCreate` caches the tracker on `TraceProcessorContext`.
- Public methods are narrowly scoped:
  - `PushSchedSwitch`
  - `AddRawSchedSwitchEvent`
  - `PushSchedSwitchCompact`
  - `PushSchedWakingCompact`
- `sched_switch_field_ids_` / `sched_waking_field_ids_` and `*_id_` members show that raw-table emission is descriptor-driven, not hardcoded string literals.
- `SchedEventState sched_event_state_` is the key internal state for reconstructing pending per-CPU scheduling context.

Dependencies:
- Context, storage IDs, and shared `SchedEventState`.
- Inherits `Destructible`, matching other context-owned importer components.

Integration role:
- Encapsulates scheduling-specific state transitions behind a tiny API so `FtraceParser` can delegate scheduler handling cleanly.
- The header also shows intended extensibility: `PushSchedSwitch` is virtual for testing.

Risks:
- Because raw addition is public, callers must preserve invariants around field ordering and pending sched state.
- The interface assumes caller already decoded or reconstructed enough event fields; misuse could desynchronize raw/sched/thread-state outputs.

Study notes:
- Read this header before the `.cc` to understand the split between normal and compact sched encodings.
- The `kSchedSwitchMaxFieldId` and `kSchedWakingMaxFieldId` constants are small but important: they encode schema expectations enforced at construction.
