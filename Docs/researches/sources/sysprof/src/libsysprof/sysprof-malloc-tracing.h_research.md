# Research: sources/sysprof/src/libsysprof/sysprof-malloc-tracing.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-malloc-tracing.h`
- Purpose: public constructor/type declaration for malloc tracing.
- Key symbols: type macros and `sysprof_malloc_tracing_new()`.
- Dependencies/integration: plugs into generic instrument selection.
- Risks/study notes: no tunables are exposed here; all behavior is the preload side effect in the `.c` file.
