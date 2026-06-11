# Research: sources/perfetto/src/tracing/core/trace_writer_impl.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/core/trace_writer_impl.cc`
Purpose: concrete producer-side packet writer that streams protobuf bytes into SMB chunks, fragments packets across chunks, annotates size patches, and handles drop/stall behavior. This is the main write-path implementation behind `TraceWriter`.

Important symbols/config: `GetNewBuffer()`, `NewTracePacket()`, `FinishTracePacket()`, `Flush()`, `ReturnCompletedChunk()`, `FinalizeFragmentIfRequired()`, and `AnnotatePatch()`. Key state is `cur_chunk_`, `patch_list_`, `drop_packets_`, `retry_new_chunk_after_packet_`, `cur_chunk_packet_count_inflated_`, fragment pointers, and `first_packet_on_sequence_`.

Integration/risk notes: dependencies are tight with `SharedMemoryArbiterImpl`, `SharedMemoryABI`, and protozero’s fragmented-writing model. The most subtle logic is handling SMB exhaustion mid-fragment: invalidating size fields, switching to the garbage chunk, preserving service recovery markers, and later emitting `previous_packet_dropped`.
