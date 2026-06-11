# Research: sources/sysprof/src/libsysprof/tests/test-list-processes.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-list-processes.c`
- CLI that prints process summaries plus address layout, mount table, and thread list for each capture process.
- Important integrations: `SysprofDocumentProcess`, `SysprofMount`, and `SysprofThreadInfo` all in one traversal.
- Study note: best single-file example here for the document-level process inspection APIs.
