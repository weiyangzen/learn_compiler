# Research: sources/mold/third-party/zlib/compress.c

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/compress.c`
- Implements simple in-memory compression helpers over the streaming deflate API. It is the convenience layer behind `compress()`, `compress2()`, and `compressBound()`.
- Important symbols/config: `compress2()` loops over potentially large inputs/outputs using `uInt max = (uInt)-1`, initializes `z_stream`, calls `deflateInit`, `deflate`, `deflateEnd`, and returns `Z_OK` only on `Z_STREAM_END`; `compressBound()` encodes the sizing heuristic.
- Dependencies/integration: includes public `zlib.h`, relies on the core deflate implementation, and translates single-shot buffers into streamed processing.
- Risks/study notes: it chunks via `uInt` to handle larger `uLong` lengths, but still depends on the caller supplying a sufficiently large destination; `compressBound()` must track `deflateInit()` defaults, as noted in the comment.
