# Research: sources/perfetto/src/protozero/test/fake_scattered_buffer.h

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/test/fake_scattered_buffer.h`
Purpose: declaration of the fixed-size chunk test delegate.

- Important symbols: class `FakeScatteredBuffer : public ScatteredStreamWriter::Delegate`, `chunk_size_`, `chunks_`, accessors and byte-dump helpers.
- Dependencies: `perfetto/protozero/scattered_stream_writer.h`, STL containers/strings.
- Integration role: lightweight mockable storage layer for scattered-writer tests.
- Risks: exposes raw chunk ownership vector by const reference; callers can inspect but must not assume contiguous global storage.
- Study notes: header comment makes the intended usage explicit: simple fixed-size chunk allocator only.
