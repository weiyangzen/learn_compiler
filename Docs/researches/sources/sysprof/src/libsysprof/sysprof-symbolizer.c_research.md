# Research: sources/sysprof/src/libsysprof/sysprof-symbolizer.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-symbolizer.c`
- Implements the abstract `SysprofSymbolizer` type and thin wrappers that dispatch to class virtuals.
- Default behavior only supplies no-op async preparation via `GTask`; `symbolize` has no fallback here and expects subclasses to provide it.
- Risks/study notes: `_sysprof_symbolizer_symbolize()` performs no defensive `NULL` vfunc check, so subclasses must populate `symbolize` or callers will dereference a missing method.
