# Research: sources/mold/third-party/zstd/lib/legacy/zstd_v05.h

Source group: `group-007444-2288ba7426f6`
Grouped report: `Docs/researches/groups/group-007444-2288ba7426f6_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_v05.h`
Purpose: public C API for the embedded legacy Zstandard v0.5 decompressor, covering one-shot decode, dictionary decode, low-level streaming decode, and buffered streaming decode.

Important symbols/configuration:
- `ZSTDv05_MAGICNUMBER` identifies v0.5 frames.
- Opaque handles:
  - `ZSTDv05_DCtx` for direct decompression state
  - `ZBUFFv05_DCtx` for buffered streaming state
- Main APIs:
  - `ZSTDv05_decompress()`
  - `ZSTDv05_decompressDCtx()`
  - `ZSTDv05_decompress_usingDict()`
  - `ZSTDv05_findFrameSizeInfoLegacy()`
- Streaming APIs:
  - `ZSTDv05_getFrameParams()`
  - `ZSTDv05_decompressBegin_usingDict()`
  - `ZSTDv05_copyDCtx()`
  - `ZSTDv05_nextSrcSizeToDecompress()`
  - `ZSTDv05_decompressContinue()`
- `ZSTDv05_parameters` exposes frame/decode metadata; comments note `windowLog` is the practically useful field for decompression.
- `ZSTDv05_strategy` is declared for structural compatibility inside `ZSTDv05_parameters`, even though this file only exposes decompression APIs.

Dependencies:
- Includes `<stddef.h>` and `../common/mem.h` for `size_t`, `U32`, and `U64`.
- Error handling is API-visible through `ZSTDv05_isError()`, `ZSTDv05_getErrorName()`, `ZBUFFv05_isError()`, and `ZBUFFv05_getErrorName()`.

Integration role:
- Defines the compatibility boundary between mold and the vendored legacy zstd decoder implementation.
- Documents the strict contract that one-shot decompression requires the exact compressed size, while the low-level streaming API requires exact chunk sizes returned by `ZSTDv05_nextSrcSizeToDecompress()`.
- Buffered `ZBUFFv05_*` offers a safer adapter for callers that cannot naturally feed exact legacy frame fragments.

Risks:
- API semantics are stricter than modern “best effort” streaming interfaces; misuse of `compressedSize`, `srcSize`, or `dstCapacity` tends to hard-fail.
- `ZSTDv05_parameters` exposes many fields irrelevant to decode callers, which can mislead users into assuming broader support.
- Comments reveal legacy/documentation drift, e.g. a typo referencing `ZSTDv01_isError()` in `findFrameSizeInfoLegacy()` docs.

Study notes:
- This header is decompression-only despite carrying a compression-style strategy enum.
- If integrating at a high level, prefer `ZBUFFv05_*`; if integrating with an existing framed/chunked transport, use `ZSTDv05_nextSrcSizeToDecompress()` + `ZSTDv05_decompressContinue()`.
- The opaque-context API means ABI-sensitive code should not assume struct layout from the header; that layout exists only in the `.c` implementation.
