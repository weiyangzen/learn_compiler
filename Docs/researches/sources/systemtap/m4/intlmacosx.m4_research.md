# Research: sources/systemtap/m4/intlmacosx.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/intlmacosx.m4`
Purpose: `gt_INTL_MACOSX` tests whether CoreFoundation APIs needed by gettext are available and sets extra link flags. Important symbols: `HAVE_CFPREFERENCESCOPYAPPVALUE`, `HAVE_CFLOCALECOPYCURRENT`, `INTL_MACOSX_LIBS`. Dependencies: CoreFoundation headers and framework linker flags. Integration role: augments gettext/libintl linkage on macOS. Risks/study notes: Apple-specific link syntax is embedded here; only link availability is tested.
