# Research: sources/systemtap/m4/codeset.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/codeset.m4`
Purpose: `AM_LANGINFO_CODESET` checks whether `<langinfo.h>` and `nl_langinfo(CODESET)` link. Important symbols: cache var `am_cv_langinfo_codeset`, define `HAVE_LANGINFO_CODESET`. Dependencies: libc locale interfaces. Integration role: feeds gettext/intl code that needs runtime character-set discovery. Risks/study notes: link-only probe says nothing about correctness of returned codeset names.
