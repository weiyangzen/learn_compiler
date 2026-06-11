# Research: sources/perfetto/src/shared_lib/stream_writer.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/shared_lib/stream_writer.cc`
Purpose: ABI glue between `PerfettoStreamWriter` POD state and `protozero::ScatteredStreamWriter`.

- Important symbols: `PerfettoStreamWriterUpdateWritePtr`, `NewChunk`, `AnnotatePatch`, `AppendBytesSlowpath`, `ReserveBytesSlowpath`.
- Dependencies: shared-lib header, protozero `ScatteredStreamWriter`, public stream-writer ABI, `PERFETTO_STREAM_WRITER_PATCH_SIZE`.
- Integration role: backs the public C writer macros/functions with slow-path calls into protozero and mirrors state back into the ABI struct via `UpdateStreamWriter`.
- Risks: correctness depends on always syncing `w->write_ptr` into the C++ writer before invoking slow paths. `AnnotatePatch` zeroes the patch region first and relies on a static-asserted patch-size ABI match.
- Study notes: `NewChunk` calls `Extend()` directly, exposing chunk rollover to C-generated serializers.
