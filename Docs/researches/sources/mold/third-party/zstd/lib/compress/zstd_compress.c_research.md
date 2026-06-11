# Research: sources/mold/third-party/zstd/lib/compress/zstd_compress.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/mold/third-party/zstd/lib/compress/zstd_compress.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/mold/third-party/zstd/lib/compress/zstd_compress.c/chunk-cf5ba47f008c-00001-of-00002_research.md` |
| 2 | 262144-345541 | `Docs/researches/chunks/sources/mold/third-party/zstd/lib/compress/zstd_compress.c/chunk-cf5ba47f008c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-cf5ba47f008c-00001-of-00002`

## `sources/mold/third-party/zstd/lib/compress/zstd_compress.c`

This chunk is the front and middle of Zstandard’s core compression implementation. It covers compression context lifecycle, parameter validation and resolution, dictionary/CDict setup, workspace sizing, match-state reset, sequence generation, entropy/statistics building, block compression, frame header/epilogue writing, one-shot compression APIs, and the beginning of streaming initialization.

Important public-facing symbols visible here include `ZSTD_compressBound()`, `ZSTD_createCCtx()`, `ZSTD_freeCCtx()`, `ZSTD_CCtx_setParameter()`, `ZSTD_CCtxParams_setParameter()`, `ZSTD_compress()`, `ZSTD_compressCCtx()`, `ZSTD_compress_usingDict()`, `ZSTD_createCDict()`, `ZSTD_freeCDict()`, `ZSTD_compress_usingCDict()`, `ZSTD_createCStream()`, and `ZSTD_resetCStream()`. Internal workhorse routines include `ZSTD_resetCCtx_internal()`, `ZSTD_reset_matchState()`, `ZSTD_buildSeqStore()`, `ZSTD_entropyCompressSeqStore_internal()`, `ZSTD_compress_frameChunk()`, `ZSTD_compressContinue_internal()`, and dictionary loaders such as `ZSTD_loadDictionaryContent()` / `ZSTD_loadZstdDictionary()`.

Key configuration is driven by compile-time macros and zstd parameters. `ZSTD_COMPRESS_HEAPMODE` selects stack vs heap context for `ZSTD_compress()`. `ZSTD_HASHLOG3_MAX` caps the auxiliary 3-byte hash table. Feature macros such as `ZSTD_MULTITHREAD` and `ZSTD_EXCLUDE_*_BLOCK_COMPRESSOR` alter available parameters, memory estimates, and strategy fallback. Runtime parameters include window/hash/chain/search logs, strategy, checksum/content/dict-ID flags, LDM, block splitter, target compressed block size, row match finder, external sequence producer behavior, buffer stability, and max block size.

Dependencies are all internal zstd components: common allocation/memory/error helpers, FSE/HUF entropy coders, histogram counting, compression internals, sequence/literal compression, strategy-specific compressors (`fast`, `double_fast`, `lazy`, `opt`), long-distance matching, superblock compression, and bit utilities. ABI/binary-tooling-relevant details include little-endian frame/block header writes (`MEM_writeLE24/32/64`), exact frame header layout in `ZSTD_writeFrameHeader()`, skippable frame emission, dictionary magic parsing, entropy table serialization, and careful `size_t`/`U32` boundary checks around table sizing and index overflow.

The integration role is central: this file coordinates the compression pipeline rather than owning every algorithm. It selects strategy-specific block compressors, manages the `ZSTD_CCtx` workspace, feeds match finders and LDM, builds `SeqStore_t`, converts sequences to entropy codes, emits blocks/frames, and exposes compatibility wrappers for deprecated APIs. `ZSTD_CStream` is treated as the same object as `ZSTD_CCtx`, so streaming setup shares most lifecycle and parameter machinery.

Risks and sharp edges visible in this chunk are mostly around state and memory correctness. Many APIs require `zcss_init` or `ZSTDcs_init` stage; violating stage assumptions returns errors or hits assertions. Static contexts cannot resize or allocate copied dictionaries. Workspace estimates must match later reservation patterns. Dictionary attach-vs-copy behavior affects table ownership and index translation. Row match finder, dedicated dictionary search, LDM, external sequence producers, and block splitting interact through many parameter gates. Several code paths explicitly guard old decoder compatibility, max-index overflow, pledged source size mismatches, and invalid external sequences.

Study notes: read `ZSTD_CCtx_params` flow first, because most decisions derive from `requestedParams -> appliedParams`. Then trace one-shot compression through `ZSTD_compress()` → `ZSTD_compressCCtx()` → `ZSTD_compress_usingDict()` → `ZSTD_compress_advanced_internal()` → `ZSTD_compressBegin_internal()` → `ZSTD_compressEnd_public()`. For block internals, follow `ZSTD_compress_frameChunk()` into `ZSTD_buildSeqStore()` and `ZSTD_entropyCompressSeqStore()`. For dictionaries, compare raw/full dictionary loading with CDict attach/copy paths, especially `ZSTD_shouldAttachDict()`, `ZSTD_resetCCtx_byAttachingCDict()`, and `ZSTD_resetCCtx_byCopyingCDict()`.

### Chunk 2: `chunk-cf5ba47f008c-00002-of-00002`

## `sources/mold/third-party/zstd/lib/compress/zstd_compress.c`

This chunk covers Zstd compression streaming, external sequence compression, compression parameter selection, and sequence producer registration. It is a late section of the compressor implementation, so many helpers/types are defined elsewhere.

Purpose:
- Implements public streaming APIs such as `ZSTD_initCStream*()`, `ZSTD_compressStream()`, `ZSTD_compressStream2()`, `ZSTD_flushStream()`, and `ZSTD_endStream()`.
- Implements compression from externally supplied sequences via `ZSTD_compressSequences()` and `ZSTD_compressSequencesAndLiterals()`.
- Provides compression-level parameter lookup through `ZSTD_getCParams()`, `ZSTD_getParams()`, `ZSTD_maxCLevel()`, `ZSTD_minCLevel()`, and `ZSTD_defaultCLevel()`.
- Registers external sequence producers with `ZSTD_registerSequenceProducer()` / `ZSTD_CCtxParams_registerSequenceProducer()`.

Important symbols and behavior:
- `ZSTD_compressStream_generic()` is the main single-thread streaming state machine. It switches on `zcs->streamStage` across `zcss_init`, `zcss_load`, and `zcss_flush`.
- `ZSTD_compressStream2()` is the central public streaming entry point. It validates buffers, performs transparent initialization, handles stable-buffer rules, delegates to multithreaded compression when enabled, otherwise calls `ZSTD_compressStream_generic()`.
- Stable buffer modes are tracked with `expectedInBuffer`, `expectedOutBufferSize`, and `stableIn_notConsumed`. `ZSTD_checkBufferStability()` enforces that callers preserve promised input/output buffers.
- `ZSTD_CCtx_init_compressStream2()` resolves requested parameters into applied parameters, initializes dictionaries, resolves block splitter/LDM/row match finder/external sequence validation/max block size/repcode search modes, and optionally initializes multithreaded compression.
- External sequence paths include:
  - `ZSTD_validateSequence()`
  - `ZSTD_finalizeOffBase()`
  - `ZSTD_transferSequences_wBlockDelim()`
  - `ZSTD_transferSequences_noDelim()`
  - `ZSTD_convertBlockSequences()`
  - `ZSTD_get1BlockSummary()`
- `convertSequences_noRepcodes()` has an AVX2 implementation under `defined(__AVX2__)` and a scalar fallback. It relies on exact ABI/layout assumptions for `ZSTD_Sequence` and `SeqDef`, guarded with `ZSTD_STATIC_ASSERT`.
- `ZSTD_get1BlockSummary()` also has an AVX2 variant under `defined(ZSTD_ARCH_X86_AVX2)` and a scalar fallback.

Dependencies visible in chunk:
- Zstd internal state/types/macros: `ZSTD_CCtx`, `ZSTD_CStream`, `ZSTD_CCtx_params`, `ZSTD_Sequence`, `SeqDef`, `BlockSummary`, `ZSTD_EndDirective`, `ZSTD_bufferMode_e`, `ZSTD_ParamSwitch_e`.
- Error/control macros: `FORWARD_IF_ERROR`, `RETURN_ERROR`, `RETURN_ERROR_IF`, `DEBUGLOG`, `UNLIKELY`, `ZSTD_STATIC_ASSERT`, `ZSTD_FALLTHROUGH`.
- Compression internals: `ZSTD_compressEnd_public()`, `ZSTD_compressContinue_public()`, `ZSTD_compressBegin_internal()`, `ZSTD_entropyCompressSeqStore()`, `ZSTD_entropyCompressSeqStore_internal()`, `ZSTD_noCompressBlock()`, `ZSTD_rleCompressBlock()`.
- Memory/encoding helpers: `ZSTD_memcpy`, `ZSTD_memset`, `MEM_writeLE24`, `MEM_writeLE32`, `ZSTD_limitCopy`.
- Optional multithreading via `ZSTD_MULTITHREAD`, using `ZSTDMT_*`.
- Optional tracing via `ZSTD_TRACE`.
- Optional AVX2 intrinsics via `<immintrin.h>`.
- Compression level table comes from `#include "clevels.h"`.

Integration role:
- This chunk sits on the API boundary between callers and the lower-level Zstd block/entropy compressor.
- Streaming APIs normalize old initialization variants into the newer `ZSTD_compressStream2()` flow.
- External-sequence APIs allow callers or external match finders to provide precomputed LZ sequences, then reuse Zstd’s entropy/block writer.
- Parameter lookup functions connect public compression levels to internal `ZSTD_compressionParameters`.
- Sequence producer registration stores callback state in requested context params for later compression initialization.

Risks and sharp edges:
- Many APIs rely on exact context state transitions; calling compression before initialization returns `init_missing`.
- Stable input/output buffer modes are strict: changed pointers, positions, or available output size produce `stabilityCondition_notRespected`.
- Several legacy behaviors treat `pss == 0` as unknown source size for compatibility, with comments saying this may change.
- External sequences are heavily validated only when `validateSequences` is enabled. Some newer conversion paths explicitly disable validation for performance.
- Explicit block delimiter mode requires delimiter sequences with `offset == 0` and `matchLength == 0`; missing or malformed delimiters are input errors.
- `ZSTD_compressSequencesAndLiterals()` cannot emit uncompressed blocks, so incompressible sequence/literal input can fail with `cannotProduce_uncompressedBlock`.
- AVX2 code depends on struct sizes and field offsets; ABI/layout changes to `ZSTD_Sequence` or `SeqDef` would break vector conversion unless the static asserts catch them.
- Multithreaded mode rejects external sequence producers and disables MT for very small pledged source sizes.

Study notes:
- Follow `ZSTD_compressStream2()` first; it is the best entry point for understanding streaming behavior.
- Then read `ZSTD_CCtx_init_compressStream2()` to understand how requested params become applied params.
- For external sequence support, compare delimiter and no-delimiter paths: `ZSTD_transferSequences_wBlockDelim()` preserves caller-defined block boundaries, while `ZSTD_transferSequences_noDelim()` may split or adjust sequences to fit block sizes.
- For binary/tooling relevance, inspect the AVX2 blocks and their `ZSTD_STATIC_ASSERT`s, because they encode assumptions about public/internal struct layout and vectorized stores.
