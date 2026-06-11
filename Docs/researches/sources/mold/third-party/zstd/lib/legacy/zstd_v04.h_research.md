# Research: sources/mold/third-party/zstd/lib/legacy/zstd_v04.h

Source group: `group-007443-94a84bfb5a8a`
Grouped report: `Docs/researches/groups/group-007443-94a84bfb5a8a_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_v04.h`
Purpose: public header for the v0.4 legacy decompression API, exposing one-shot, direct-streaming, and buffered-streaming entry points.

Important symbols/configuration:
- One-shot API: `ZSTDv04_decompress`, `ZSTDv04_decompressDCtx`, `ZSTDv04_isError`, `ZSTDv04_findFrameSizeInfoLegacy`.
- Direct streaming API uses opaque `ZSTDv04_Dctx` with `ZSTDv04_resetDCtx`, `ZSTDv04_nextSrcSizeToDecompress`, `ZSTDv04_decompressContinue`.
- Buffered streaming API uses opaque `ZBUFFv04_DCtx` with create/free/init, optional `ZBUFFv04_decompressWithDictionary`, `ZBUFFv04_decompressContinue`, error helpers, and recommended buffer-size helpers.
- Version discriminator is `ZSTDv04_magicNumber 0xFD2FB524`.

Dependencies and integration role:
- Only depends on `<stddef.h>`.
- This is the consumer-facing contract for legacy v0.4 decode paths; it hides all context layout and internal FSE/HUF machinery.

Risks:
- Comments still reference `ZSTDv01_isError()` in a few places, reflecting copy-forward legacy documentation rather than exact API naming.
- The direct and buffered streaming APIs require strict caller sequencing; misuse of `nextSrcSizeToDecompress`/`decompressContinue` or dictionary lifetime will break decoding.

Study notes:
- The header clearly shows that v0.4 is materially richer than v0.3: dictionary-aware buffered decompression is part of the public surface.
- ABI-wise, both `ZSTDv04_Dctx` and `ZBUFFv04_DCtx` are opaque, so compatibility depends on symbol presence rather than struct layout exposure.
