# Research: sources/mold/third-party/zstd/lib/legacy/zstd_v01.h

Source group: `group-007442-7cd19ca35b60`
Grouped report: `Docs/researches/groups/group-007442-7cd19ca35b60_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_v01.h`
- Purpose: public API surface for the v0.1 legacy decoder.
- Important symbols/configuration: exports one-shot decode (`ZSTDv01_decompress()`), frame sizing (`ZSTDv01_findFrameSizeInfoLegacy()`), error test (`ZSTDv01_isError()`), DCtx lifecycle, and streaming decode functions. It also exposes `ZSTDv01_magicNumber` and `ZSTDv01_magicNumberLE` for format detection.
- Dependencies: only requires `<stddef.h>` and opaque `ZSTDv01_Dctx`; callers do not need direct access to FSE/HUF internals.
- Integration role: this header is the stable boundary other legacy-selection code can include to probe and decode v0.1 frames without pulling in the large implementation details from `zstd_v01.c`.
- Risks: comments still reference generic `ZSTD_*` names in places, which can mislead readers about whether the API is versioned or modern; `ZSTDv01_decompressDCtx()` takes `void* ctx` rather than `ZSTDv01_Dctx*`, so type safety is weaker than the rest of the interface.
- Study notes: this file is intentionally narrow; almost all behavior, validation, and compatibility logic lives in the `.c` file.
