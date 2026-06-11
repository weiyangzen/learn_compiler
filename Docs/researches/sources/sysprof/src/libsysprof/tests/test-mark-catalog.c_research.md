# Research: sources/sysprof/src/libsysprof/tests/test-mark-catalog.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-mark-catalog.c`
- CLI that catalogs marks by group/name from a capture.
- Important API: `sysprof_document_catalog_marks()` producing grouped models of `SysprofMarkCatalog`.
- Study note: shows marks can be consumed as higher-level grouped metadata, not only as raw frames.
