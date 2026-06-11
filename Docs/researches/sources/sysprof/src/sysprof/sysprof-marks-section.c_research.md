# Research: sources/sysprof/src/sysprof/sysprof-marks-section.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-marks-section.c`
Purpose: top-level marks section tying summary table, mark chart, and mark table together. Important symbols: action `"markssection.toggle-group"` iterates all catalog wrappers and flips `visible` for matching `sysprof_mark_catalog_get_group()`; `format_mark_label()` joins mark name/message for UI; init sorts summary by median descending. Dependencies: mark chart/table widgets, section model, sampled/session/time-series helpers, chart layer types. Integration role: orchestrator for mark-focused analysis UI. Risks/study notes: group toggling is O(n catalogs) and group-name based; no deduping/normalization of group names is visible here.
