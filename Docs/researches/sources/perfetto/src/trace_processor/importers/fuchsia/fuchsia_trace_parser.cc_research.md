# Research: sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_parser.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_parser.cc`
- Purpose: full parser for Fuchsia FXT records after tokenization/sorting, translating event and scheduler records into Perfetto slices, counters, flows, sched slices, and thread-state rows.
- Important symbols: `ParseArgs` decodes FXT arg headers/types and supports inline or indexed strings; `Parse` branches on record type (`kEvent`, `kSchedulerEvent`) and event subtype, converting timestamps via `RecordCursor`; event handling covers instant/counter/duration/async/flow forms, while scheduler handling supports legacy context switches, modern context switches, and thread wakeups. `SwitchFrom`, `SwitchTo`, and `Wake` manage per-thread open rows in `sched_slice_table` and `thread_state_table`, including `waker_utid` and `waker_id`.
- Dependencies/integration: depends on `FuchsiaRecord`, `fuchsia_trace_utils`, `ProcessTracker`, `SliceTracker`, `FlowTracker`, `CpuTracker`, `TrackTracker`, `TrackCompressor`, stats, and storage tables. The counter path uses a dedicated `fuchsia_counter` blueprint keyed by process and trace-derived name.
- Risks/study notes: parser is stateful via `threads_`; out-of-order scheduler records would corrupt durations. Non-numeric FXT counter args increment stats and are skipped. Unknown record types hit `DFATAL`; unknown scheduler event types are only logged/skipped.
