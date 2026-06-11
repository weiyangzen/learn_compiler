# Research: sources/perfetto/src/trace_processor/importers/common/process_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/process_tracker.h`
Declares the full process/thread tracking API and the priority enums for naming sources. Important design points: one-to-many `tids_` for recycled threads, `pending_assocs_`/`pending_parent_assocs_` for deferred linkage, namespaced PID/TID maps, and explicit swapper accessors. Integration role is foundational for almost every importer that needs process context. Study note: comments explicitly acknowledge historical design debt around multiple active UTIDs per TID.
