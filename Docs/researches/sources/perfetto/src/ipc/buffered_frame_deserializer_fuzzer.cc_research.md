# Research: sources/perfetto/src/ipc/buffered_frame_deserializer_fuzzer.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/ipc/buffered_frame_deserializer_fuzzer.cc`
- Purpose: fuzz target feeding arbitrary bytes into `BufferedFrameDeserializer` in maximal chunks.
- Important symbols/config: loops `BeginReceive()`/`EndReceive()` until input exhausted or oversized-frame rejection occurs.
- Dependencies/integration: exercises parsing robustness with libFuzzer entrypoint `LLVMFuzzerTestOneInput`.
- Risks/study notes: fuzz target does not inspect decoded frames; it is a crash/UB harness rather than semantic oracle.
