# Research: sources/mold/third-party/zstd/zlibWrapper/zstd_zlibwrapper.h

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/zstd_zlibwrapper.h`
- Purpose: public wrapper header exposing zlib-prefixed APIs plus runtime controls for enabling zstd behavior.
- Key symbols/deps: defines `Z_PREFIX`, includes `<zlib.h>`, exports `zstdVersion`, `ZWRAP_useZSTDcompression`, `ZWRAP_setPledgedSrcSize`, `ZWRAP_deflateReset_keepDict`, `ZWRAP_setDecompressionType`, `ZWRAP_isUsingZSTDdecompression`, `ZWRAP_inflateReset_keepDict`.
- Integration/risk/study: this header is the ABI entrypoint consumers compile against; study the comments carefully because they document important semantic differences, especially process-wide toggles and dictionary/reset expectations.
