# Research: sources/perfetto/src/trace_processor/importers/ftrace/mali_gpu_event_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/mali_gpu_event_tracker.h`
- Purpose: API and state layout for Mali-specific event parsing.
- Important symbols: `kFirstMcuStateId`/`kLastMcuStateId` define the valid MCU state field-id interval; `mcu_state_names_` is an indexed lookup table keyed by `field_id - kFirstMcuStateId`.
- Dependencies/integration: depends on generated ftrace descriptors and `TrackId`/`StringId` storage types.
- Risks/study notes: `ParseMaliGpuMcuStateEvent` requires field ids inside the contiguous range; out-of-range ids are fatal in implementation.
