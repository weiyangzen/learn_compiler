# Research: sources/sysprof/src/libsysprof/sysprof-debuginfod-symbolizer.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-debuginfod-symbolizer.c`
- Purpose: symbolizer that resolves user-space addresses via ELF mappings and lazily downloads debug info through `debuginfod`.
- Important symbols/config: `GInitable` creation fails cleanly when debuginfod support is unavailable; `symbolize()` uses `SysprofAddressLayout` lookup, ELF loader caching, build-id fetch, debug-link injection, and address-to-symbol conversion.
- Dependencies/integration: optional Meson dependency, `SysprofElfLoader`, `SysprofDebuginfodTask`, private document loader/task APIs, and mount namespace/path resolution.
- Risks/study notes: caches failures by path, not build-id, so path reuse edge cases could suppress future success; only user-space/native mmap lookups are handled, not kernel/context-switch paths.
