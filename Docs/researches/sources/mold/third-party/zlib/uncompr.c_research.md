# Research: sources/mold/third-party/zlib/uncompr.c

Source group: `group-007432-63d9e269cc5b`
Grouped report: `Docs/researches/groups/group-007432-63d9e269cc5b_research.md`

## `sources/mold/third-party/zlib/uncompr.c`
- Purpose: Implements the simple buffer-to-buffer decompression helpers `uncompress2()` and `uncompress()` on top of streaming inflate.
- Important symbols/configuration: `uncompress2()` slices `uLong` lengths into `uInt` chunks using `max = (uInt)-1`, initializes a local `z_stream`, and uses a one-byte fallback buffer when `*destLen == 0` to distinguish an empty output buffer from an incomplete stream. Final error mapping converts `Z_STREAM_END` to `Z_OK` and `Z_NEED_DICT` to `Z_DATA_ERROR`.
- Dependencies/integration: Depends only on public `zlib.h`, but defines `ZLIB_INTERNAL` before inclusion. It is part of the convenience API layered over `inflateInit/inflate/inflateEnd`.
- Risks: The caller must already know or overprovision the full uncompressed size; otherwise the API can only report `Z_BUF_ERROR`/`Z_DATA_ERROR` after partial output. The return-code mapping is intentionally simplified and hides dictionary-specific handling from callers.
- Study notes: This is the clearest example of how zlib wraps the streaming engine into single-call convenience APIs while still preserving large-length support beyond `uInt`.
