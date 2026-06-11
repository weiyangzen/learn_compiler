# Research: sources/sysprof/src/libsysprof/tests/test-print-file.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-print-file.c`
- CLI that looks up an embedded capture file by path and writes its raw bytes to stdout.
- Important APIs: `sysprof_document_lookup_file()` and `sysprof_document_file_dup_bytes()`.
- Risks/study notes: writes raw bytes directly; no text/binary distinction and no partial streaming.
