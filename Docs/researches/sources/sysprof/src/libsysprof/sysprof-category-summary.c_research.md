# Research: sources/sysprof/src/libsysprof/sysprof-category-summary.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-category-summary.c`
- Purpose: implements read-only category summary objects and localized category-name mapping.
- Important symbols/config: exposes `category`, `category-name`, and `fraction`; `_sysprof_callgraph_category_get_name()` maps enum values to translatable labels.
- Dependencies/integration: used by frame summarization results and depends on `sysprof-enums.h` plus gettext macros.
- Risks/study notes: `get_fraction()` divides by `total` with no explicit zero guard; callers currently seem expected to avoid zero-total summaries.
