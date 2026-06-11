# Research: sources/mold/third-party/zstd/lib/legacy/zstd_v06.h

Source group: `group-007445-d849bca405cf`
Grouped report: `Docs/researches/groups/group-007445-d849bca405cf_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_v06.h`
- Purpose: public legacy API declaration for zstd v0.6 decompression, dictionary use, streaming decode, buffered streaming (`ZBUFFv06_*`), and error helpers.
- Important symbols/configuration:
  - Export macro `ZSTDLIBv06_API` enables Windows DLL export when `_WIN32 && ZSTDv06_DLL_EXPORT==1`.
  - Core APIs: `ZSTDv06_decompress`, `ZSTDv06_decompressDCtx`, `ZSTDv06_decompress_usingDict`.
  - Frame/stream APIs: `ZSTDv06_getFrameParams`, `ZSTDv06_decompressBegin_usingDict`, `ZSTDv06_copyDCtx`, `ZSTDv06_nextSrcSizeToDecompress`, `ZSTDv06_decompressContinue`.
  - Buffered APIs: `ZBUFFv06_createDCtx/freeDCtx`, `ZBUFFv06_decompressInit`, `ZBUFFv06_decompressInitDictionary`, `ZBUFFv06_decompressContinue`, recommended buffer size helpers.
  - Types: opaque `ZSTDv06_DCtx`, opaque `ZBUFFv06_DCtx`, and `ZSTDv06_frameParams` with `frameContentSize` and `windowLog`.
  - Constant `ZSTDv06_MAGICNUMBER` identifies v0.6 frames.
- Dependencies:
  - Only requires `<stddef.h>` directly.
  - Implementation expects matching definitions in `zstd_v06.c`; there is no compressor surface here despite `ZSTDv06_compressBound` being declared.
- Integration role:
  - This is the ABI surface legacy callers compile against while linking the implementation object.
  - Opaque context types hide the large decoder tables and buffers defined in the `.c` file.
  - Streaming contract is explicit: caller must feed exactly `ZSTDv06_nextSrcSizeToDecompress()` bytes to `ZSTDv06_decompressContinue()`.
- Risks:
  - Header exposes legacy APIs only; mixing with newer zstd structs or assumptions would be unsafe.
  - `ZSTDv06_findFrameSizeInfoLegacy` comment has a likely typo referencing `ZSTDv01_isError()`, which can mislead readers but not ABI.
  - Include guard ends as `ZSTDv06_BUFFERED_H` instead of `ZSTDv06_H`; harmless for preprocessing, but signals this file was adapted from older split headers.
  - Declares `ZSTDv06_compressBound` without visible implementation in the provided `.c` chunk; consumers need the full legacy library set, not this file alone.
- Study notes:
  - Treat this as the external contract, then map each function to the implementation state machine in `zstd_v06.c`.
  - The most important semantic differences versus one-shot decode are dictionary initialization and the exact-input-size rule in streaming mode.
  - Buffer size helpers document intended throughput units: input about `128 KiB + 3`, output `128 KiB`, matching internal block/header handling.
