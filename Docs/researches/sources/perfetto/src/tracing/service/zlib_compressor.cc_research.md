# Research: sources/perfetto/src/tracing/service/zlib_compressor.cc

Source group: `group-007559-7742fb135689`
Grouped report: `Docs/researches/groups/group-007559-7742fb135689_research.md`

## `sources/perfetto/src/tracing/service/zlib_compressor.cc`
Implements zlib-based compression of multiple `TracePacket`s into a single `TracePacket` containing `compressed_packets`.

Important symbols:
- Build gate: `#if !PERFETTO_BUILDFLAG(PERFETTO_ZLIB) #error`.
- Internal `Preamble` plus `GetPreamble<id>()`: serializes length-delimited proto tags/lengths so compressed content remains tokenizable as nested proto data.
- `PreambleToSlice`: copies preamble bytes into an owned `Slice`.
- `ZlibPacketCompressor`:
  - `PushPacket(const TracePacket&)`: prefixes each input packet with a `Trace::packet` field preamble, then streams all slices into zlib.
  - `PushData(...)`: incremental `deflate(Z_NO_FLUSH)`.
  - `Finish()`: drains with `Z_FINISH`, collects output slices, then wraps them in a new `TracePacket` using `TracePacket::compressed_packets` field preamble.
  - `NewOutputSlice()` / `PushCurSlice()`: manage fixed-size compressed output slices.
- Public `ZlibCompressFn(std::vector<TracePacket>*)`: compresses whole packet vector in place into either empty output or a single compressed packet.

Dependencies and integration:
- Uses zlib `deflateInit/deflate/deflateEnd`.
- Uses Perfetto protozero utilities to synthesize encoded field tags and lengths.
- Uses `TracePacket`, `Slice`, and proto field numbers from `trace.pbzero.h` and `trace_packet.pbzero.h`.
- The generated compressed stream is intentionally a valid serialized `Trace` embedded inside a `TracePacket`.

Risks:
- Compression object assumes strict lifecycle: `Finish()` at most once, then destroy; misuse is only documented in comments, not type-enforced.
- `PushData` casts input to `Bytef*` with `const_cast`; zlib API requires mutable pointer type even though input is not mutated.
- `Preamble` buffer is fixed at 16 bytes; current tag/varint sizes fit, and there is a `DCHECK`, but this is still a hardcoded assumption.
- `PushCurSlice()` records partially filled slices; callers depend on exact `avail_out` accounting for correctness.

Study notes:
- The key design detail is not “compress bytes” but “compress bytes while preserving packet boundaries in the decompressed representation.”
- Output slice sizing is coordinated with service packet-slice limits via the header constant and unit test.
