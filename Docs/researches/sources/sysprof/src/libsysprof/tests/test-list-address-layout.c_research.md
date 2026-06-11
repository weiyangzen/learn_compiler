# Research: sources/sysprof/src/libsysprof/tests/test-list-address-layout.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-list-address-layout.c`
- CLI that prints memory maps for a chosen PID from a capture.
- Important logic: loads unsymbolized document, finds matching `SysprofDocumentProcess`, iterates `sysprof_document_process_list_memory_maps()`.
- Study note: direct inspection tool for address-layout reconstruction.
