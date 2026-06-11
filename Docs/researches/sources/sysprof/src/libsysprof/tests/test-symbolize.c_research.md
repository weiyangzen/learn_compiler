# Research: sources/sysprof/src/libsysprof/tests/test-symbolize.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-symbolize.c`
- CLI for end-to-end document symbolization over traceable frames, with switches for bundled symbols, debug dirs, kallsyms source, debuginfod, and silent mode.
- Important setup: builds `SysprofMultiSymbolizer` from bundled/kallsyms/ELF/jitmap and optional debuginfod backends, then prints per-frame stack addresses and resolved symbol metadata.
- Study note: practical map of the public symbolization pipeline from loader configuration to `sysprof_document_symbolize_traceable()` output.
