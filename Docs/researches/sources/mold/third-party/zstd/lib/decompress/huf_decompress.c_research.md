# Research: sources/mold/third-party/zstd/lib/decompress/huf_decompress.c

Source group: `group-007439-167c862589a1`
Grouped report: `Docs/researches/groups/group-007439-167c862589a1_research.md`

## `sources/mold/third-party/zstd/lib/decompress/huf_decompress.c`
Implements Huffman decompression for zstd literals, including DTable construction, single-symbol (`X1`) and double-symbol (`X2`) decoders, 1-stream and 4-stream variants, runtime selection, and optional fast paths using BMI2/asm-compatible loops.

Important symbols/configuration:
- `HUF_DECODER_FAST_TABLELOG` controls eligibility for the fast decoder tables.
- Feature macros: `HUF_ENABLE_FAST_DECODE`, `HUF_FORCE_DECOMPRESS_X1`, `HUF_FORCE_DECOMPRESS_X2`, `DYNAMIC_BMI2`, `ZSTD_ENABLE_ASM_X86_64_BMI2`.
- `DTableDesc` is the compact header copied from `HUF_DTable` to identify `maxTableLog`, `tableType`, `tableLog`.
- `HUF_DecompressFastArgs` packages four stream pointers, output cursors, bit containers, and bounds for fast C/ASM loops.
- X1 path types/functions: `HUF_DEltX1`, `HUF_readDTableX1_wksp()`, `HUF_decodeStreamX1()`, `HUF_decompress{1,4}X1_*`.
- X2 path types/functions: `HUF_DEltX2`, `HUF_readDTableX2_wksp()`, `HUF_fillDTableX2*()`, `HUF_decodeStreamX2()`, `HUF_decompress{1,4}X2_*`.
- Selector APIs: `HUF_selectDecoder()`, `HUF_decompress1X_DCtx_wksp()`, `HUF_decompress4X_hufOnly_wksp()`, `HUF_decompress{1,4}X_usingDTable()`.

Dependencies:
- Bitstream/FSE/HUF/common internals from `../common/*`.
- Runtime CPU feature selection via flags/BMI2 target attributes.
- Assembly fast loops declared externally from `huf_decompress_amd64.S`.

Integration role:
- Central literal Huffman decode engine used during zstd frame decompression.
- Builds or consumes Huffman decoding tables and dispatches to the fastest safe decoder based on table shape, CPU features, and buffer sizes.

Risks:
- Many fast-path preconditions are architecture-specific: little-endian, 64-bit, minimum stream sizes, specific `tableLog`.
- Corruption detection relies on careful pointer and bitstream bounds checks; the fast loops intentionally allow some pointer relationships that are only validated at boundaries.
- The X2 table-building logic is dense and easy to break because it encodes two-symbol sequences, multiple ranks, and rescaled tables.
- Different compile-time flags can materially change which decoder bodies are reachable.

Study notes:
- Split reading into three layers: DTable construction, scalar decoders, fast-loop wrappers/dispatch.
- `HUF_DecompressFastArgs_init()` is the key contract for both C and asm fast loops.
- `tableType` in `DTableDesc` is the main discriminator between X1 and X2 decode tables.
