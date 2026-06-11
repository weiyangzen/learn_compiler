# Research: sources/mold/third-party/zstd/lib/legacy/zstd_v03.c

Source group: `group-007443-94a84bfb5a8a`
Grouped report: `Docs/researches/groups/group-007443-94a84bfb5a8a_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_v03.c`
Purpose: single-file legacy decompressor for Zstandard v0.3 frames, with embedded low-level helpers for endian-safe memory access, backward bitstream decoding, FSE decoding, Huffman decoding, block parsing, one-shot decompression, frame-size probing, and a direct streaming API.

Important symbols/configuration:
- `ZSTD_magicNumber` is `0xFD2FB523`, binding this decoder to v0.3 frames only.
- Compile-time knobs include `ZSTD_MEMORY_USAGE`, `ZSTD_HEAPMODE`, `ZSTD_LEGACY_SUPPORT`, FSE/HUF table-log constants, `BLOCKSIZE`, and sequence coding limits like `LLbits`, `MLbits`, `Offbits`.
- Core state is `struct ZSTDv03_Dctx_s`, which stores FSE decode tables, block-stream phase, expected next input size, literal buffer, and prefix-history pointers.
- Public wrappers exported at bottom: `ZSTDv03_decompress`, `ZSTDv03_createDCtx`, `ZSTDv03_freeDCtx`, `ZSTDv03_resetDCtx`, `ZSTDv03_nextSrcSizeToDecompress`, `ZSTDv03_decompressContinue`, plus `ZSTDv03_findFrameSizeInfoLegacy`.

Dependencies and integration role:
- Includes `zstd_v03.h` plus shared zstd internals from `../common/compiler.h` and `../common/error_private.h`, but most algorithmic machinery is compiled inline inside this TU.
- Acts as a compatibility decoder for old compressed artifacts inside mold’s vendored zstd copy; callers only need the thin versioned API from `zstd_v03.h`.
- Uses internal error protocol via `ERROR(...)`, `ERR_isError`, `ERR_getErrorName`-style helpers embedded here.

Notable implementation flow:
- Frame parsing: `ZSTD_getcBlockSize` decodes 3-byte block headers and tags `bt_compressed`, `bt_raw`, `bt_rle`, `bt_end`.
- Literals: `ZSTD_decodeLiteralsBlock` handles compressed/HUF, raw, and RLE literal sub-blocks.
- Sequences: `ZSTD_decodeSeqHeaders`, `ZSTD_decodeSequence`, and `ZSTD_execSequence` rebuild literal/match streams using FSE-coded LL/ML/offset tables.
- Streaming mode is a simple 3-phase state machine over frame header, block header, and block content.

Risks:
- RLE blocks at the top-level block layer are explicitly unsupported and return `ERROR(GENERIC)`.
- Heavy pointer arithmetic and “wildcopy” over-copy semantics rely on carefully maintained guards; this is typical performance C but fragile for maintenance.
- `ZSTD_decodeSequence` and match-copy logic contain late corruption correction paths rather than hard fail-fast parsing.
- Visible API mismatch: header declares `ZSTDv03_decompressDCtx`, but this file does not export that exact symbol; only internal `ZSTD_decompressDCtx` exists and wrappers omit it.

Study notes:
- Read in layers: `MEM_*`/`BIT_*` first, then FSE/HUF table construction, then `ZSTD_decompressSequences`, then frame/block orchestration.
- This file is effectively a snapshot of early zstd internals, not a thin adapter around modern common code.
