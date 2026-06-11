# Research: sources/sysprof/src/libsysprof/sysprof-document-allocation.h

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-allocation.h`
Public API for allocation frame inspection: address, size, free flag, and a declared `sysprof_document_allocation_get_tid()`. In the provided source there is no matching exported `get_tid()` implementation, so header/implementation ABI parity should be verified.
