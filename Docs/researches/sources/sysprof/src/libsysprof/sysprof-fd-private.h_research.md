# Research: sources/sysprof/src/libsysprof/sysprof-fd-private.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-fd-private.h`
- Purpose: private boxed type for owning/duplicating raw Unix file descriptors.
- Key symbols: opaque `SysprofFD`; `sysprof_fd_peek()`, `_steal()`, `_dup()`, `_free()`; boxed `GType`.
- Dependencies/integration: lightweight utility for passing FDs through GObject/value APIs without exposing bare integers.
- Risks/study notes: ownership semantics are explicit but private; users must distinguish non-owning `peek` from ownership-transferring `steal`.
