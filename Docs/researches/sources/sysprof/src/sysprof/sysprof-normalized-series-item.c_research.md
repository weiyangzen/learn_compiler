# Research: sources/sysprof/src/sysprof/sysprof-normalized-series-item.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-normalized-series-item.c`
Purpose: wrapper object holding an original series item plus a normalized `[0,1]` double value. Important symbols: construct-only `item` and `value` properties; getters expose underlying item and computed value. Dependencies: plain GObject only. Integration role: output item type for `SysprofNormalizedSeries`. Risks/study notes: no type specialization for `item`; consumers must know expected underlying object type.
