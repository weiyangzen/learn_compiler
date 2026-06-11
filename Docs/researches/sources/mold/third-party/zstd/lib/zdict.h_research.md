# Research: sources/mold/third-party/zstd/lib/zdict.h

Source group: `group-007446-d637ecc465ea`
Grouped report: `Docs/researches/groups/group-007446-d637ecc465ea_research.md`

## `sources/mold/third-party/zstd/lib/zdict.h`
- Purpose: public header for dictionary training/finalization APIs, separate from runtime compression/decompression headers.
- Important symbols/configuration: stable APIs include `ZDICT_trainFromBuffer()`, `ZDICT_finalizeDictionary()`, `ZDICT_getDictID()`, `ZDICT_getDictHeaderSize()`, `ZDICT_isError()`, and `ZDICT_getErrorName()`. `ZDICT_params_t` controls compression level, logging verbosity, and explicit `dictID`. Under `ZDICT_STATIC_LINKING_ONLY`, advanced COVER / fastCover / legacy trainers and their parameter structs are exposed.
- Dependencies: only `<stddef.h>` directly; symbol visibility is managed with `ZDICTLIB_API`, `ZDICTLIB_VISIBLE`, `ZDICTLIB_HIDDEN`, and Windows DLL import/export macros.
- Integration role: defines the dictionary-builder ABI for creating raw-content or full zstd dictionaries that other zstd APIs can consume. The static-only block clearly separates stable shared-library symbols from experimental or advanced entry points.
- Risks: the header explicitly calls out that attacker-controlled dictionaries during decompression can cause arbitrary output bytes, even if the library should stay memory-safe. Training quality depends heavily on sample count and representativeness. The static-only APIs are documented as unstable for dynamic-library use. Deprecation handling is compiler-specific and can vary.
- Study notes: the documentation is unusually operational: it explains when dictionaries help, recommended sizes (`~100KB`), sample-volume heuristics (`~100x` dictionary size), and the distinction between raw-content dictionaries and full zstd dictionaries with entropy tables.
