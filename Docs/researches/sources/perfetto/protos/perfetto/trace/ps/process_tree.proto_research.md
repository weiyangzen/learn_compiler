# Research: sources/perfetto/protos/perfetto/trace/ps/process_tree.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/ps/process_tree.proto`
Purpose: system-derived process/thread inventory metadata. Important symbols: `ProcessTree.Process`, `Thread`, `cmdline_is_comm`, namespace IDs (`nspid`, `nstid`), creation time, `is_kthread`, and `collection_end_timestamp`. Integration role: `TracePacket.process_tree`, distinct from newer `TrackDescriptor`-based descriptors. Risks/study: messages are incremental and non-exhaustive by design, so consumers must merge across packets and tolerate missing threads.
