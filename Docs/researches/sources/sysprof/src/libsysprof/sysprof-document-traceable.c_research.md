# Research: sources/sysprof/src/libsysprof/sysprof-document-traceable.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-traceable.c`
- Purpose: defines `SysprofDocumentTraceable` as a `SysprofDocumentFrame` interface for frames that carry stack traces and thread identity.
- Key symbols: `G_DEFINE_INTERFACE`; interface properties `"stack-depth"` and `"thread-id"`; thin dispatchers `sysprof_document_traceable_get_stack_depth()`, `_get_stack_address()`, `_get_stack_addresses()`, `_get_thread_id()`.
- Dependencies/integration: depends on implementers providing vfuncs in `SysprofDocumentTraceableInterface`; used by higher-level document symbolization and callgraph code.
- Risks/study notes: wrappers assume interface methods are present; only `_get_stack_addresses()` validates `self`, so incomplete implementers can crash at runtime.
