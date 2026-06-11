# Research: sources/perfetto/include/perfetto/public/stream_writer.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/public/stream_writer.h`
Thin inline wrapper around the stream-writer ABI struct/functions for chunked serialization. Core symbols are `PerfettoStreamWriterAvailableBytes`, append/reserve fast paths, `AppendByte`, and `GetWrittenSize`; slow paths/new-chunk operations are delegated to ABI functions from `stream_writer_abi.h`. It integrates under ProtoZero/public C message writers and is performance-sensitive due to heavy inlining and branch prediction macros. Main risk is caller contract violations: unsafe variants require enough space, and `ReserveBytes` assumes the requested size fits within a single delegate chunk.
