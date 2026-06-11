# Research: sources/perfetto/src/trace_processor/importers/etw/file_io_tracker.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/file_io_tracker.cc`
Purpose: large ETW file-I/O tracker that reconstructs per-thread file operation slices, keyed primarily by IRP. It pre-interns event names and file-info-class names, parses many ETW file I/O message variants into arg callbacks, starts/ends slices via `TrackCompressor`, and records zero-duration fallback slices for missing IRPs or unmatched start/end pairs.
Integration: called by `EtwParser` for all visible ETW file I/O payload variants. Risks/study notes: correctness depends on IRP reuse/end matching; unmatched starts are force-closed when an IRP is reused, unmatched ends are recorded as synthetic zero-duration `EndOperation` slices, and all orphaned starts must be drained via `OnEventsFullyExtracted()` to avoid state leakage.
