# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-condition.h

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-condition.h`
- Purpose: public API for building and using capture filter conditions.
- Key symbols/config: exported ref/unref/copy plus constructors for logical composition and predicates over types, time ranges, pids, counters, and file paths.
- Dependencies/integration: forms the query vocabulary consumed by `SysprofCaptureCursor`.
- Risks/study notes: API is intentionally simple and immutable-by-construction from the caller’s perspective.
