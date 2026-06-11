# Research: sources/sysprof/src/libsysprof/sysprof-mark-catalog.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-mark-catalog.h`
- Purpose: public API for summarized mark catalogs.
- Key symbols: type declaration and getters for group/name/min/max/average/median duration.
- Dependencies/integration: returned from `sysprof_document_catalog_marks()`, often via `GListModel` consumers.
- Risks/study notes: public API exposes summary statistics but not mutation, matching its read-only construction pattern.
