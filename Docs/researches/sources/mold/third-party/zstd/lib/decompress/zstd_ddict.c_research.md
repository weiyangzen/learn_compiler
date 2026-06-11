# Research: sources/mold/third-party/zstd/lib/decompress/zstd_ddict.c

Source group: `group-007439-167c862589a1`
Grouped report: `Docs/researches/groups/group-007439-167c862589a1_research.md`

## `sources/mold/third-party/zstd/lib/decompress/zstd_ddict.c`
Implements the decompression dictionary object (`ZSTD_DDict`) and all logic that depends on its internal layout: allocation policy, dictionary ownership, entropy-table loading, static initialization, and copying dictionary parameters into a `ZSTD_DCtx`.

Important symbols/configuration:
- `struct ZSTD_DDict_s` stores:
  - optional owned `dictBuffer`
  - `dictContent`/`dictSize`
  - parsed `ZSTD_entropyDTables_t entropy`
  - `dictID`
  - `entropyPresent`
  - allocator `cMem`
- Accessors: `ZSTD_DDict_dictContent()`, `ZSTD_DDict_dictSize()`, `ZSTD_getDictID_fromDDict()`, `ZSTD_sizeof_DDict()`, `ZSTD_estimateDDictSize()`.
- Initialization/load path:
  - `ZSTD_initDDict_internal()`
  - `ZSTD_loadEntropy_intoDDict()`
  - `ZSTD_createDDict_advanced()`
  - `ZSTD_initStaticDDict()`
- Runtime integration:
  - `ZSTD_copyDDictParameters()` copies dictionary window pointers, entropy tables, and repcodes into a live `ZSTD_DCtx`.

Dependencies:
- Uses allocation wrappers, shared memory helpers, `cpu.h` feature includes, FSE/HUF static-linking-only internals, and `zstd_decompress_internal.h`.
- Optionally includes legacy support headers when `ZSTD_LEGACY_SUPPORT` is enabled, though no legacy-specific code is shown in this snippet.

Integration role:
- Converts a raw/full dictionary blob into a reusable decompression-side object that avoids repeated entropy parsing.
- Supplies a ready-to-use dictionary state to the decompressor context.

Risks:
- `byRef` dictionaries require caller-managed lifetime; misuse causes dangling dictionary pointers during decompression.
- `dictContentType` controls whether non-magic buffers are accepted as raw content or rejected as corrupted.
- `ZSTD_copyDDictParameters()` mutates multiple dictionary-related pointers in `ZSTD_DCtx`; any mismatch with decompressor expectations would be high impact.

Study notes:
- The main branch point is ownership (`byRef` vs `byCopy`) plus content interpretation (`rawContent`, `fullDict`, `auto`).
- `entropyPresent` is the switch between “content-only prefix dictionary” and “full entropy-preloaded dictionary”.
