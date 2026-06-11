# Research: sources/sysprof/src/sysprof/sysprof-pair.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-pair.c`
Purpose: trivial generic two-object container. Important symbols: construct-only `first` and `second` object properties, released in `finalize()`. Dependencies: GObject only. Integration role: used by network section to keep RX/TX counter pairs together. Study note: no typed getters are provided, so most access is likely via property bindings in UI/templates.
