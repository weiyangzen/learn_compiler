# Research: sources/mold/third-party/zstd/lib/decompress/zstd_ddict.h

Source group: `group-007439-167c862589a1`
Grouped report: `Docs/researches/groups/group-007439-167c862589a1_research.md`

## `sources/mold/third-party/zstd/lib/decompress/zstd_ddict.h`
Internal header exposing decompression-dictionary helpers beyond the public `zstd.h` API. It mainly provides accessors for stored dictionary content and a helper to copy parsed dictionary parameters into a decompression context.

Important symbols/configuration:
- Declares `ZSTD_DDict_dictContent()`, `ZSTD_DDict_dictSize()`, and `ZSTD_copyDDictParameters()`.
- Notes that creation/free/size APIs are already published in `zstd.h`.

Dependencies:
- Includes `zstd_deps.h` for `size_t` and `zstd.h` for public types like `ZSTD_DDict`.
- Depends on `ZSTD_DCtx` being visible through included internal/public headers in the compile unit.

Integration role:
- Small bridge header for internal decompression code that needs direct dictionary-content access or context population without exposing `ZSTD_DDict` internals.

Risks:
- Minimal by itself; the main risk is tight coupling to `ZSTD_DCtx` and `ZSTD_DDict` internal expectations.

Study notes:
- Treat this as a companion to `zstd_ddict.c`; it exposes the few internal hooks the rest of decompression needs.
