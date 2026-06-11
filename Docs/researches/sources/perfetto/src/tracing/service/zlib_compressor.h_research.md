# Research: sources/perfetto/src/tracing/service/zlib_compressor.h

Source group: `group-007559-7742fb135689`
Grouped report: `Docs/researches/groups/group-007559-7742fb135689_research.md`

## `sources/perfetto/src/tracing/service/zlib_compressor.h`
Declares the zlib trace-packet compression entry point and exposes the slice-size constant used by the implementation and tests.

Important symbols/configuration:
- `static constexpr size_t kZlibCompressSliceSize = 128 * 1024 - 512;`
- `void ZlibCompressFn(std::vector<TracePacket>*);`

Dependencies and integration:
- Depends only on `perfetto/ext/tracing/core/trace_packet.h`.
- Comment says the constant matches `TracingServiceImpl::kMaxTracePacketSliceSize`, which is verified in tests rather than enforced here directly.

Risks:
- Cross-file constant coupling is informal in the header and can drift if tests are not run.
- API mutates its argument in place and collapses many packets into one, which callers must expect.

Study notes:
- This is a deliberately narrow interface: one constant plus one transform function.
