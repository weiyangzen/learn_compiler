# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_sched_event_tracker.cc

Source group: `group-007508-1ddf596208ba`
Grouped report: `Docs/researches/groups/group-007508-1ddf596208ba_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_sched_event_tracker.cc`
Purpose: specialized scheduler-event normalizer for `sched_switch` and compact `sched_switch`/`sched_waking` encodings. It translates raw scheduler transitions into raw ftrace rows, sched slices, and thread-state updates.

Important symbols/configuration:
- Constructor preloads descriptor-derived `StringId` arrays for `sched_switch` and `sched_waking` fields; raw insertion later relies on proto field order.
- `PushSchedSwitch` handles normal decoded events:
  - updates next/prev thread names
  - closes prior per-CPU pending sched slice
  - inserts raw ftrace event
  - opens next sched slice
  - pushes thread-state transition
- `PushSchedSwitchCompact` reconstructs missing `prev_*` fields from `SchedEventState`; first event per CPU is intentionally skipped for slice construction because context is incomplete.
- `PushSchedWakingCompact` infers the emitting thread (`common_pid`) from per-CPU sched state and can emit raw-only or raw+thread-state results.
- `TaskStateToStringId` converts Linux raw prev-state bits via `TaskState::FromRawPrevState`, using kernel version from `SystemInfoTracker`.

Dependencies:
- Uses `ProcessTracker`, `SchedEventTracker`, `ThreadStateTracker`, `StatsTracker`, `CpuTracker`, and `TraceStorage`.
- Depends on `SchedEventState` as per-CPU pending state memory and on `ftrace_descriptors` for schema metadata.

Integration role:
- This file is the scheduler-specific complement to `FtraceParser`: `FtraceParser` dispatches sched events here instead of handling all slice/thread-state bookkeeping itself.
- It ensures scheduler events populate three layers consistently:
  - raw `ftrace_event_table`
  - `sched_slice_table`
  - thread-state transitions / waking events

Risks:
- Compact decoding assumes event continuity and valid prior per-CPU state; early loss or disabled `sched_switch` causes skipped compact waking/switch events.
- Pending-slice closure depends on matching `prev_pid` against remembered `last_pid`; mismatches are only counted in stats.
- Raw-field insertion order is semantically important and easy to break if proto schemas evolve.

Study notes:
- This file is much smaller than `ftrace_parser.cc` and captures a reusable Perfetto pattern: keep subsystem-specific temporal logic in a dedicated tracker rather than in the generic parser.
- Follow `PushSchedSwitch` first, then `PushSchedSwitchCompact`; the compact path explains what state must be reconstructed when trace encoding is optimized.
