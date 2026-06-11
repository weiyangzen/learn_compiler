# Research: sources/sysprof/src/libsysprof/sysprof-malloc-tracing.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-malloc-tracing.c`
- Purpose: instrument that enables malloc tracing for spawned targets via `LD_PRELOAD`.
- Key symbols: `sysprof_malloc_tracing_prepare()` looks up the recording’s `SysprofSpawnable` and adds `PACKAGE_LIBDIR"/libsysprof-memory-" API_VERSION_S ".so"` to preload.
- Dependencies/integration: depends on spawnable-aware recordings and the separately built `libsysprof-memory` preload library.
- Risks/study notes: only affects spawned targets; attached/external processes are not instrumented by this code path.
