# Research: sources/sysprof/src/libsysprof/sysprof-document-allocation.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-allocation.c`
Defines allocation frames as `SysprofDocumentFrame` subtypes and implements `SysprofDocumentTraceable` so allocation records can expose stack depth, stack addresses, and thread id alongside allocation address/size/free-ness. The notable risk is `sysprof_document_allocation_get_stack_address()` using `SYSPROF_DOCUMENT_FRAME_UINT16()` on an address slot, which looks like truncation for a 64-bit address field; `is_free` is derived solely from `alloc_size == 0`.
