# Research: sources/sysprof/src/libsysprof/tests/test-list-jitmap.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-list-jitmap.c`
- CLI that prints JIT address-to-name mappings embedded in capture jitmap frames.
- Important APIs: `sysprof_document_list_jitmaps()`, `sysprof_document_jitmap_get_size()`, `sysprof_document_jitmap_get_mapping()`.
- Study note: straightforward reference for consumers of runtime-generated symbol maps.
