# Research: sources/perfetto/src/shared_lib/stream_writer.h

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/shared_lib/stream_writer.h`
Purpose: inline helper for mirroring visible writer state from protozero into the C ABI struct.

- Important symbol: `perfetto::UpdateStreamWriter`.
- Dependencies: public `stream_writer_abi.h`, protozero `scattered_stream_writer.h`.
- Integration role: shared by heap-buffer and data-source paths after any operation that may move the active chunk or write pointer.
- Risks: `written_previously` is cast to `size_t`; very large streams would depend on the ABI type width matching expectations.
- Study notes: only snapshots current range pointers and cumulative bytes; it does not own or validate memory.
