# Research: sources/perfetto/src/shared_lib/heap_buffer.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/shared_lib/heap_buffer.cc`
Purpose: shared-library heap buffer ABI for constructing/copying/destroying scattered protozero output buffers.

- Important symbols: `PerfettoHeapBufferCreate`, `PerfettoHeapBufferCopyInto`, `PerfettoHeapBufferDestroy`.
- Dependencies: public `heap_buffer.h`, `protozero::ScatteredHeapBuffer`, shared-lib `stream_writer.h`.
- Integration role: gives C API users a self-owned serialization buffer plus a `PerfettoStreamWriter` view suitable for generated C proto emitters.
- Risks: caller must keep `PerfettoStreamWriter.write_ptr` in sync; functions explicitly push `w->write_ptr` back into the underlying `ScatteredStreamWriter` before copying/destroying. Fixed initial/growth sizes are hardcoded to `4096`.
- Study notes: copy-out walks `ScatteredHeapBuffer::GetSlices()` and only copies each slice’s used range.
