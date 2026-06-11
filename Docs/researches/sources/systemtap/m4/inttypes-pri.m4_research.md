# Research: sources/systemtap/m4/inttypes-pri.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/inttypes-pri.m4`
Purpose: `gt_INTTYPES_PRI` verifies whether `PRI*` macros from `<inttypes.h>` are usable string literals. Important symbols: `PRI_MACROS_BROKEN`, substituted shell var of same name, cache var `gt_cv_inttypes_pri_broken`. Dependencies: `<inttypes.h>`. Integration role: protects formatting code in intl from broken AIX-style headers. Risks/study notes: narrow probe but ABI-impactful where format macros are embedded in public headers or message formatting code.
