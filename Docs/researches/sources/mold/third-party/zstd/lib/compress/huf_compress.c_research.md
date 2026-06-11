# Research: sources/mold/third-party/zstd/lib/compress/huf_compress.c

Source group: `group-007436-9b9891c7eb32`
Grouped report: `Docs/researches/groups/group-007436-9b9891c7eb32_research.md`

## `sources/mold/third-party/zstd/lib/compress/huf_compress.c`
Purpose: Huffman encoder implementation for zstd, including table construction/serialization, compressed-size estimation, and 1-stream / 4-stream Huffman bitstream generation with workspace-aware APIs.

Important symbols/configuration:
- Core node/table types:
  - `nodeElt`
  - `rankPos`
  - `huffNodeTable`
  - workspace structs `HUF_CompressWeightsWksp`, `HUF_WriteCTableWksp`, `HUF_buildCTable_wksp_tables`, `HUF_compress_tables_t`
- Workspace handling:
  - `HUF_WORKSPACE_MAX_ALIGNMENT`
  - `HUF_alignUpWorkspace()`
- Huffman table serialization:
  - `HUF_compressWeights()` compresses weight lists via FSE
  - `HUF_readCTableHeader()`, `HUF_writeCTableHeader()`
  - `HUF_writeCTable_wksp()`
  - `HUF_readCTable()`
  - `HUF_getNbBitsFromCTable()`
- Tree construction and validation:
  - `HUF_sort()`, bucket strategy via `HUF_getIndex()`
  - `HUF_buildTree()`
  - `HUF_setMaxHeight()` enforces max code length while preserving canonical validity
  - `HUF_buildCTableFromTree()`
  - `HUF_buildCTable_wksp()`
  - `HUF_estimateCompressedSize()`
  - `HUF_validateCTable()`
- Bitstream writer:
  - custom `HUF_CStream_t`
  - `HUF_initCStream()`, `HUF_addBits()`, `HUF_flushBits()`, `HUF_closeCStream()`
  - `HUF_compress1X_usingCTable_internal_body_loop()` with aggressive unrolling
- Compression entry points:
  - `HUF_compress1X_usingCTable()`
  - `HUF_compress4X_usingCTable()`
  - `HUF_compress1X_repeat()`
  - `HUF_compress4X_repeat()`
- CPU/dispatch tuning:
  - dynamic BMI2 specialization under `DYNAMIC_BMI2`
  - `HUF_flags_*` influence optimal depth, repeat-table preference, suspected incompressibility checks
- Heuristics:
  - incompressibility sampling constants `SUSPECT_INCOMPRESSIBLE_SAMPLE_SIZE` and `_RATIO`
  - 4-stream compression uses a 6-byte jump table for first three segment sizes

Dependencies:
- `zstd_deps.h`, `compiler.h`, `bitstream.h`
- `hist.h` for frequency counts
- `fse.h` for weight/header compression
- `huf.h` for public Huffman types/constants
- `error_private.h`, `bits.h`
- Architecture helpers via `MEM_32bits()` and endian write helpers

Integration role:
- Implements zstd’s Huffman literal compression path.
- Reuses FSE internally to compress Huffman table weights, so this file sits at the intersection of both entropy coders.
- Repeat-table support makes it stateful across blocks for better compression/speed tradeoffs.

Risks:
- Heavy reliance on workspace size/alignment and exact table layout.
- Many functions return `0` for “not compressible” or “insufficient room”, while true failures use error-coded `size_t`; callers must branch carefully.
- `HUF_setMaxHeight()` is subtle canonical-tree repair logic; modifications risk invalid tables or worse compression.
- Stream-writing fast paths assume tight bounds (`HUF_tightCompressBound`) and table-log-specific unroll safety.
- Repeat-table reuse can regress correctness if `HUF_validateCTable()` checks are bypassed.

Study notes:
- This file is best understood in phases: histogram -> sort/build tree -> cap height -> serialize table -> encode stream.
- The custom `HUF_CStream_t` differs materially from generic `BIT_CStream_t`; the comments explain the reversed/top-bit packing model.
- The 1X vs 4X split is a major integration point: same CTable, different framing and throughput tradeoff.
- If tracing compression decisions, `HUF_compress_internal()` is the main orchestrator and best entry point.
