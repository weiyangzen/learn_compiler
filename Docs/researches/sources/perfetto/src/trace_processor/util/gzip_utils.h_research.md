# Research: sources/perfetto/src/trace_processor/util/gzip_utils.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/gzip_utils.h`
Purpose: declares the streaming decompressor interface and compile-time capability probe `IsGzipSupported()`. Important API pieces are `ResultCode`, `Result`, `InputMode`, `FeedAndExtract` callback loop, `ExtractOutput`, `Reset`, `DecompressFully`, and `AvailIn`. Integration role: abstracts chunked decompression for both `.gz` and raw deflate payloads. Study note: `FeedAndExtract` guarantees it will not return `kOk`, which is a subtle contract callers can rely on.
