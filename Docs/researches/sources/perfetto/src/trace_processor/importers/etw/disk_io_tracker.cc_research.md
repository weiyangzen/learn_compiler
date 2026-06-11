# Research: sources/perfetto/src/trace_processor/importers/etw/disk_io_tracker.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/disk_io_tracker.cc`
Purpose: ETW disk-I/O event parser that emits scoped slices per thread. It decodes `DiskIoEtwEvent`, maps opcodes to human-readable names, builds a per-event args callback, interns a compressed per-thread track via `TrackCompressor`, and calls `slice_tracker->Scoped`.
Integration: invoked from `EtwParser` for `decoder.disk_io()`. Risks/study notes: unknown opcodes increment `stats::missing_disk_io_event_name`; duration comes from ETW `response_time` and defaults to zero, so absent timing data degrades into instant/scoped slices.
