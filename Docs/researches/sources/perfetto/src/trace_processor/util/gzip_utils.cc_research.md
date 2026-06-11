# Research: sources/perfetto/src/trace_processor/util/gzip_utils.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/gzip_utils.cc`
Purpose: provides streaming gzip/raw-deflate decompression, with a real zlib-backed implementation gated by `PERFETTO_ZLIB` and a stubbed erroring fallback otherwise. Important methods are constructor window-bit selection, `Feed`, `ExtractOutput`, `Reset`, `AvailIn`, and static `DecompressFully`; resource cleanup is via `unique_ptr<z_stream_s, Deleter>`. Integration role: trace processor utility for compressed input handling without forcing zlib support in all builds. Risks/study notes: constructor ignores zlib return codes, `ExtractOutput` treats `Z_BUF_ERROR` as need-more-input, and non-zlib builds compile successfully but always fail at runtime.
