# Research: sources/sysprof/src/libsysprof/sysprof-document-file-chunk.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-file-chunk.c`
Wraps `SysprofCaptureFileChunk` as a frame object exposing `is-last`, payload size, path, and raw chunk bytes. Integration-wise it is the low-level unit later aggregated by `SysprofDocumentFile`.
