# Research: sources/perfetto/src/tracing/core/trace_writer_impl_unittest.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/core/trace_writer_impl_unittest.cc`
Purpose: extensive behavioral spec for packet writing, fragmentation, patching, dropping, scraping visibility, and flush behavior. It reconstructs packets from SMB plus patch IPCs to validate end-to-end correctness.

Important symbols/config: helpers `CopyPayloadAndApplyPatches()`, `GetPacketsFromShmemAndPatches()`, `GetFirstChunkBeingWritten()`, `GetChunkFragments()`, and `PatchKey`. Tests cover manual `TakeStreamWriter()`, nested-message patches, producer-vs-service patching, repeated exhaustion, garbage-chunk wrapping, and scrapable-packet count inflation.

Study/risk notes: this is the strongest source for understanding chunk flags like `kFirstPacketContinuesFromPrevChunk`, `kLastPacketContinuesOnNextChunk`, and `kChunkNeedsPatching`. It also shows intended recovery semantics when packets are partially lost, including how invalid sizes cause the service to discard fragments.
