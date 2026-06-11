# Research: sources/mold/third-party/zstd/lib/compress/zstd_compress_superblock.c

Source group: `group-007437-3c022dcad6f0`
Grouped report: `Docs/researches/groups/group-007437-3c022dcad6f0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_superblock.c`
- Purpose: splits a “super block” into multiple zstd sub-blocks targeting `targetCBlockSize`, reusing a single entropy analysis where possible.
- Important symbols/configuration: `ZSTD_compressSubBlock_literal()`, `ZSTD_compressSubBlock_sequences()`, `ZSTD_compressSubBlock()`, `ZSTD_estimateSubBlockSize*()`, `sizeBlockSequences()`, `ZSTD_compressSubBlock_multi()`, and `ZSTD_compressSuperBlock()`. It tracks whether literal/sequence entropy headers have been written and uses estimated budgets to partition sequences.
- Dependencies: includes zstd internals, histogram counting, sequence/literal compressors, and entropy metadata types from `zstd_compress_internal.h`.
- Integration role: sits above ordinary block compression when `targetCBlockSize` is active; it consumes the already-built `zc->seqStore`, builds block entropy stats once, then emits multiple compressed blocks or falls back to uncompressed tails.
- Risks: several compatibility guards intentionally avoid producing tiny compressed sequence sections that older zstd decoders mis-handle; if entropy tables never get written when required, the whole optimization is abandoned. Repcodes must be recomputed if trailing data is emitted raw.
- Study notes: the key design is “estimate first, then partition, then compress, with graceful fallback.” This file is mainly policy/orchestration; the actual entropy coding stays delegated to literals/sequences helpers.
