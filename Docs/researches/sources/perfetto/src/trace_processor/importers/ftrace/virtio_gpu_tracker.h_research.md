# Research: sources/perfetto/src/trace_processor/importers/ftrace/virtio_gpu_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/virtio_gpu_tracker.h`
- Purpose: public API and nested queue-state class for virtio-gpu parsing.
- Important symbols: `VirtioGpuQueue::start_timestamps_` tracks outstanding unfenced seqnos; top-level `ParseVirtioGpu` is field-id dispatch.
- Dependencies/integration: depends on `base::StringView`, `FlatHashMap`, and storage types.
- Risks/study notes: queue-local state means reordering across control/cursor queues is isolated, but unmatched responses simply disappear after a slice end attempt.
