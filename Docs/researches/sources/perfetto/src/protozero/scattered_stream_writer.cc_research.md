# Research: sources/perfetto/src/protozero/scattered_stream_writer.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/scattered_stream_writer.cc`
Purpose: core scattered-buffer writer implementation that advances across delegate-provided chunks and supports deferred patching/reservations.

- Important symbols: `ScatteredStreamWriter::Delegate::~Delegate`, `Delegate::AnnotatePatch`, `ScatteredStreamWriter::Reset`, `Extend`, `WriteBytesSlowPath`, `ReserveBytes`.
- Dependencies: `perfetto/protozero/scattered_stream_writer.h`, `perfetto/base/logging.h`, `std::min`; relies on `Delegate::GetNewBuffer()` and `ContiguousMemoryRange`.
- Integration role: low-level sink used by protozero encoders and shlib stream-writer ABI glue; `Reset` accumulates `written_previously_`, `Extend` swaps to a fresh chunk, slow path handles cross-chunk copies, `ReserveBytes` supports later in-place patching.
- Risks: `ReserveBytes` assumes requested size fits in a single fresh buffer; failure is DCHECK-only here. The debug-only `memset` is ABI-compat baggage for older services, so behavior differs by build mode. Chunk lifetime/pinning is delegated externally.
- Study notes: patching semantics are intentionally abstracted through `AnnotatePatch`; comments point at `TraceWriterImpl` as the special delegate that may relocate chunks.
