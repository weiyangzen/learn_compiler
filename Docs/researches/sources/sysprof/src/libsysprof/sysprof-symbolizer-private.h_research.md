# Research: sources/sysprof/src/libsysprof/sysprof-symbolizer-private.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-symbolizer-private.h`
- Private base-class contract for symbolizers: `setup`, async `prepare`, `prepare_finish`, and synchronous `symbolize`.
- Depends on document loader/document/process/address-layout/mount namespace/string intern tables plus public `sysprof-symbolizer.h` and `sysprof-symbol.h`.
- Integration role: central vtable used by concrete symbolizer backends and orchestration layers like multi-symbolizer/document loader.
