# Research: sources/sysprof/src/libsysprof/sysprof-symbol-cache-private.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-symbol-cache-private.h`
- Private GObject declaration for `SysprofSymbolCache`, plus the internal cache API: `new`, `lookup`, `take`, and `populate_packed`.
- Depends on GLib/GObject and `sysprof-symbol.h`; the API is clearly meant for internal symbolization/storage paths, not public consumption.
- Study note: `populate_packed()` exposes the cache’s serialization role into packed symbol tables, so this header is the bridge between live symbol objects and capture-embedded symbol metadata.
