# Research: sources/perfetto/src/tracing/service/zlib_compressor_unittest.cc

Source group: `group-007559-7742fb135689`
Grouped report: `Docs/researches/groups/group-007559-7742fb135689_research.md`

## `sources/perfetto/src/tracing/service/zlib_compressor_unittest.cc`
Tests end-to-end correctness and slice sizing for `ZlibCompressFn`.

Important symbols/test helpers:
- `CreateTracePacket(F)`: builds a `TracePacket` from generated proto messages.
- `CopyTracePacket` / `CopyTracePackets`: deep-copy slice storage so repeated compression attempts do not alias original buffers.
- `RandomString(size_t)`: deterministic pseudo-random bytes with seed `0`.
- `Decompress(const std::string&)`: inflates zlib-compressed payload for verification.
- `static_assert(kZlibCompressSliceSize == TracingServiceImpl::kMaxTracePacketSliceSize);`
- Tests:
  - `Empty`: leaves empty vector unchanged.
  - `End2EndCompressAndDecompress`: verifies two test packets become one compressed packet whose decompressed payload parses as a `Trace` containing the original packet payloads.
  - `MaxSliceSize`: keeps adding large random payload packets until compressed output exceeds max slice size, then asserts every output `Slice::size` is `<= kMaxTracePacketSliceSize`.

Dependencies and integration:
- Uses generated full protobuf APIs (`trace.gen.h`, `trace_packet.gen.h`, `test_event.gen.h`) for parse/serialize assertions.
- Pulls `TracingServiceImpl` only to validate the shared size constant.
- Uses zlib inflate directly for black-box verification.

Risks:
- `RandomString` recreates the RNG each call with the same seed, so every invocation returns the same byte sequence for a given size; fine for determinism, but weaker coverage than varied randomness.
- `Decompress` uses a fixed 1024-byte staging buffer and loops correctly, but tests zlib stream integrity only, not adversarial/corrupt inputs.
- `MaxSliceSize` validates slice size bounds, not compression ratio or performance.

Study notes:
- The tests codify the intended wire shape: compressed payload must decode into a valid `Trace`, not arbitrary concatenated packet bytes.
- The static assertion is the explicit ABI/configuration link between compressor slice sizing and tracing-service packet constraints.
