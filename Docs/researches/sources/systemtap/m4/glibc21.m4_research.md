# Research: sources/systemtap/m4/glibc21.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/glibc21.m4`
Purpose: `gl_GLIBC21` detects glibc >= 2.1 or uClibc. Important symbols: cache var `ac_cv_gnu_library_2_1`, substituted `GLIBC21`. Dependencies: `<features.h>` macros. Integration role: another intl portability switch for newer libc behaviors. Risks/study notes: broad “yes” for any uClibc may overapproximate capability.
