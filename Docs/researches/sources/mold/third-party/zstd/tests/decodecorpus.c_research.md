# Research: sources/mold/third-party/zstd/tests/decodecorpus.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/decodecorpus.c`
- Purpose: corpus generator and decoder self-test tool that synthesizes random zstd frames or raw compressed blocks, optionally with dictionaries, then either writes them out or validates decoding paths.
- Key symbols/config: large global buffers, `frame_t`, `dictInfo`, `opts`, `generateFrame()`, `generateCompressedBlock()`, `runTestMode()`, `generateCorpus()`, `generateCorpusWithDict()`, plus many helpers for frame headers, literals, sequences, blocks, checksums, and random distributions.
- Dependencies/integration: tightly coupled to zstd internals via `zstd_internal.h`, `zdict.h`, `compress/zstd_compress.c`, `decompress/zstd_decompress_block.h`, FSE/HUF helpers, and deprecated block decompression APIs; also drives dictionary generation with `ZDICT_finalizeDictionary()`.
- Risks/study notes: this is ABI-sensitive test tooling, not a stable public-API client; it relies on private structs/constants and duplicated encoder logic. Static buffer limits (`MAX_DECOMPRESSED_SIZE_LOG`, `g_maxBlockSize`) bound generation, and command-line options `--block-type` / `--literal-type` allocate small heap objects without cleanup, acceptable only because this is short-lived CLI code.
