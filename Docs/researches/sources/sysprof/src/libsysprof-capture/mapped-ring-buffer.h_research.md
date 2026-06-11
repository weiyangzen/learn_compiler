# Research: sources/sysprof/src/libsysprof-capture/mapped-ring-buffer.h

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/src/libsysprof-capture/mapped-ring-buffer.h`
- Purpose: internal API declaration for the mapped ring buffer transport.
- Key symbols/config: opaque `MappedRingBuffer`, callback type `MappedRingBufferCallback`, hidden/internal constructors and reader/writer operations.
- Dependencies/integration: uses `SYSPROF_INTERNAL` visibility and public macro wrappers from `sysprof-macros.h`.
- Risks/study notes: not public ABI; callback contract is subtle because `length` is in/out and must be reduced to consumed bytes by the caller.
