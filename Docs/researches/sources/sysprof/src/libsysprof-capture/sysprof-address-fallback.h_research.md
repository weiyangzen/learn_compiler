# Research: sources/sysprof/src/libsysprof-capture/sysprof-address-fallback.h

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-address-fallback.h`
- Purpose: non-Linux fallback definitions for perf context sentinel addresses.
- Key symbols/config: defines `PERF_CONTEXT_*` negative constants matching Linux perf conventions.
- Dependencies/integration: included by `sysprof-address.c` when `<linux/perf_event.h>` is unavailable.
- Risks/study notes: preserves ABI/logic portability for capture consumers on non-Linux platforms, but only for symbolic interpretation, not actual perf collection.
