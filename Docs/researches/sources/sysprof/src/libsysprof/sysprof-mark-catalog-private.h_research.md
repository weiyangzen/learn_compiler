# Research: sources/sysprof/src/libsysprof/sysprof-mark-catalog-private.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-mark-catalog-private.h`
- Purpose: private constructor for mark-catalog summary objects.
- Key symbols: `_sysprof_mark_catalog_new(group, name, items, min, max, avg, med)`.
- Dependencies/integration: constructed by `SysprofDocument` mark-catalog code from grouped mark bitsets.
- Risks/study notes: private because callers should consume `SysprofMarkCatalog` but not synthesize it directly.
