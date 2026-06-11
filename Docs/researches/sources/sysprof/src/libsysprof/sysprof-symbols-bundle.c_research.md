# Research: sources/sysprof/src/libsysprof/sysprof-symbols-bundle.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-symbols-bundle.c`
- Implements a `SysprofInstrument` that post-processes a recording by loading it back through a document loader, symbolizing it, serializing symbol data, and attaching it as `__symbols__`.
- Important flow: duplicate recording FD, create loader, assemble `SysprofMultiSymbolizer` with ELF and optional debuginfod symbolizers, load document, call `_sysprof_document_serialize_symbols()`, then `_sysprof_recording_add_file_data()`.
- Integration role: converts runtime symbol resolution into embedded capture assets so later viewers can use bundled symbols offline.
- Risks/study notes: augmentation is asynchronous via `dex_scheduler_spawn`; debuginfod creation failures are downgraded to warnings; embedded file path/key is hard-coded.
