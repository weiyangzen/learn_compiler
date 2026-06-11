# Research: sources/sysprof/src/sysprof/sysprof-mark-filter.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-mark-filter.c`
Purpose: `GtkFilter` that matches frames whose time offsets fall inside any non-zero-duration mark interval from a catalog. Important symbols: custom RB-tree interval index (`SysprofMarkFilterNode`) augmented with subtree `max`; `populate_intervals()` converts mark absolute times to document-relative spans; `sysprof_mark_filter_match()` performs interval-tree lookup in roughly O(log n). Dependencies: `SysprofDocument`, `SysprofMarkCatalog`, document frames/marks, BSD-style `tree.h`. Integration role: efficient reusable filter for time-overlap queries against marks. Risks/study notes: comparator likely has a bug (`end_nsec >` case returns `-1` instead of `1`), which can corrupt RB ordering; on duplicate interval insertion, population aborts early after freeing the new node, so later marks are skipped.
