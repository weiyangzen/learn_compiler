# Research: sources/mold/third-party/zstd/lib/legacy/zstd_v03.h

Source group: `group-007443-94a84bfb5a8a`
Grouped report: `Docs/researches/groups/group-007443-94a84bfb5a8a_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_v03.h`
Purpose: public C header for the v0.3 legacy decompressor API.

Important symbols/configuration:
- Declares one-shot decompression: `ZSTDv03_decompress`.
- Declares legacy frame inspection helper: `ZSTDv03_findFrameSizeInfoLegacy`.
- Declares error test: `ZSTDv03_isError`.
- Declares opaque streaming context type `ZSTDv03_Dctx` and direct streaming functions `ZSTDv03_resetDCtx`, `ZSTDv03_nextSrcSizeToDecompress`, `ZSTDv03_decompressContinue`.
- Version discriminator is `ZSTDv03_magicNumber 0xFD2FB523`.

Dependencies and integration role:
- Only depends on `<stddef.h>`.
- Serves as the stable integration boundary for code that must decode v0.3 frames without including the large internal legacy implementation.

Risks:
- Comment text says errors can be checked with `ZSTDv01_isError()`, which is inconsistent with the actual v0.3 API naming.
- Declares `ZSTDv03_decompressDCtx(void* ctx, ...)`; the provided `.c` file does not visibly export a matching public symbol, so consumers relying on that declaration may hit link failures depending on build wiring.

Study notes:
- The header is intentionally narrow; all ABI-relevant context layout remains opaque.
- When auditing callers, verify whether they use only the exported wrappers that are actually defined in `zstd_v03.c`.
