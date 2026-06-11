# Research: sources/sysprof/src/libsysprof/sysprof-document-sample.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-sample.c`
Sample frame subtype implementing `SysprofDocumentTraceable` so stack samples can surface depth, addresses, and thread id. As with allocation frames, `get_stack_address()` uses `SYSPROF_DOCUMENT_FRAME_UINT16()` on an address element, which looks like truncation; the multi-address path correctly uses `UINT64`.
