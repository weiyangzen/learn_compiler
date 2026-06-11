# Research: sources/sysprof/src/libsysprof/sysprof-categories-private.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-categories-private.h`
- Purpose: private interface for rule-based callgraph categorization.
- Important symbols/config: constructor/free plus `sysprof_categories_lookup()`.
- Dependencies/integration: used by callgraph categorization code and backed by the compiled `categories.txt` resource.
- Risks/study notes: private-only, so rule format and API are free to evolve.
