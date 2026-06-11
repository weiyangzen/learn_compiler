# Research: sources/perfetto/src/trace_processor/importers/ftrace/mali_gpu_event_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/mali_gpu_event_tracker.cc`
- Purpose: handles selected Mali GPU interrupt and MCU-state tracepoints, turning them into slices on CPU or global Mali tracks.
- Important symbols: constructor interns many string ids and pre-registers a contiguous MCU state field-id range via `RegisterMcuState`; `ParseMaliGpuIrqEvent` dispatches CSF interrupt start/end to a per-CPU `cpu_mali_irq` track; `ParseMaliGpuMcuStateEvent` maintains a single `mali_mcu_state` slice by ending the prior state and beginning the new one.
- Dependencies/integration: relies on `TrackTracker`, `SliceTracker`, `StatsTracker`, and pbzero Mali event types. `ParseMaliCSFInterruptStart/End` attach `info_val` args to the slice lifecycle.
- Risks/study notes: several interned IDs (`mali_KCPU_*`) are not used in the visible code, suggesting either partial feature coverage or dead state. MCU state tracking assumes single linear state progression; overlapping or missing events are not repaired beyond stats.
