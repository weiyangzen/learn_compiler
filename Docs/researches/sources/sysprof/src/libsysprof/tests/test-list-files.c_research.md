# Research: sources/sysprof/src/libsysprof/tests/test-list-files.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-list-files.c`
- CLI that lists embedded file paths stored in a capture.
- Important integration: `sysprof_document_list_files()` and `SysprofDocumentFile` path retrieval.
- Study note: ties into features like symbol bundles or subprocess-output instruments that inject files.
