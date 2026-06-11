# Research: sources/mold/third-party/zstd/lib/compress/zstd_compress_literals.c

Source group: `group-007437-3c022dcad6f0`
Grouped report: `Docs/researches/groups/group-007437-3c022dcad6f0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_literals.c`
- Purpose: implements literals-section encoding, covering raw literals, RLE literals, and Huffman-compressed literals with reuse of previous Huffman tables.
- Important symbols/configuration: `ZSTD_noCompressLiterals()`, `ZSTD_compressRleLiteralsBlock()`, `ZSTD_compressLiterals()`, local `allBytesIdentical()`, and `ZSTD_minLiteralsToCompress()`. Header size selection depends on literal size; compression decisions depend on strategy, `disableLiteralCompression`, `suspectUncompressible`, and BMI2.
- Dependencies: uses `zstd_compress_literals.h`, which brings in `zstd_compress_internal.h`; relies on Huffman APIs like `HUF_compress1X_repeat` / `4X_repeat`, `MEM_writeLE*`, `ZSTD_minGain()`, and block-type enums like `set_basic`, `set_rle`, `set_repeat`, `set_compressed`.
- Integration role: this is the literal encoder used by normal block compression and also conceptually mirrored by superblock sub-block literal compression; it updates `nextHuf` so later blocks can use repeat mode efficiently.
- Risks: fallback behavior is important because compressed output can expand; the `cLitSize == 1` path is ambiguous between “single-symbol alphabet” and actual one-byte compressed output, so it explicitly rechecks the source for tiny inputs.
- Study notes: the practical decision tree is: disabled/too small -> raw, single repeated byte -> RLE, otherwise try Huffman and require minimum gain. The header packing logic is ABI-relevant because it defines how literal block metadata is serialized.
