# Research: sources/sysprof/src/libsysprof/sysprof-elf-symbolizer.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-elf-symbolizer.h`
- Purpose: public constructor/configuration API for ELF-backed symbolization.
- Key symbols: manual type macros, `sysprof_elf_symbolizer_new()`, and debug-dir accessors.
- Dependencies/integration: derives from public `SysprofSymbolizer`.
- Risks/study notes: API exposes directory configuration but not the loader itself, keeping cache/path-resolution internals private.
