# Research: sources/mold/third-party/zstd/tests/fuzz/zstd_frame_info.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/zstd_frame_info.c`
- Purpose: fuzz fast frame-inspection helpers that consume compressed input without performing full decompression.
- Important symbols:
  - Local `ZSTD_FrameHeader zfh`.
  - Calls a broad set of query APIs: content-size helpers, frame-size helpers, dict ID extraction, frame-header parsing, and `ZSTD_isFrame()`.
- Dependencies: `fuzz_helpers.h`, `zstd_helpers.h`, Zstd helper APIs.
- Integration role: lightweight parser fuzz target for header/frame metadata functions that may be used independently of decompression.
- Risks:
  - No assertions on return values; this is purely “must not crash”.
  - `size == 0` rewrites `src = NULL`, specifically probing null/empty handling.
- Study notes: useful for covering cheap parser entry points that might otherwise be underexercised by full round-trip fuzzers.
