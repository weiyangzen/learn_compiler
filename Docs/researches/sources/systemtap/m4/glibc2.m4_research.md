# Research: sources/systemtap/m4/glibc2.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/glibc2.m4`
Purpose: `gt_GLIBC2` checks for GNU libc version 2+ excluding uClibc. Important symbols: cache var `ac_cv_gnu_library_2`, substituted shell var `GLIBC2`. Dependencies: `<features.h>` macros `__GNU_LIBRARY__`, `__GLIBC__`, `__UCLIBC__`. Integration role: low-level feature selector used by intl/gettext portability code. Risks/study notes: preprocess-only probe; alternate libcs emulating glibc headers may still behave differently.
