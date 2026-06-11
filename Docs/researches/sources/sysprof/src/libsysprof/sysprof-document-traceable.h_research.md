# Research: sources/sysprof/src/libsysprof/sysprof-document-traceable.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-traceable.h`
- Purpose: public interface declaration for trace-bearing document frames.
- Key symbols: `G_DECLARE_INTERFACE(SysprofDocumentTraceable, ...)`; vfunc table with `get_stack_depth`, `get_stack_address`, `get_stack_addresses`, `get_thread_id`; public accessors exported with `SYSPROF_AVAILABLE_IN_ALL`.
- Dependencies/integration: inherits from `SysprofDocumentFrame`; shared ABI boundary for samples/allocations or other stack-carrying frame types.
- Risks/study notes: `stack-depth` is `guint` but property range caps at `G_MAXUINT16`, matching capture format assumptions.
