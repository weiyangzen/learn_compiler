# Research: sources/systemtap/m4/nls.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/nls.m4`
Purpose: `AM_NLS` parses `--disable-nls` and exports `USE_NLS`. Important symbols: `USE_NLS`. Dependencies: Autoconf option handling only. Integration role: top-level switch consumed by gettext and later by `main.cxx` via `ENABLE_NLS`. Risks/study notes: simple macro, but it is the root user-facing toggle for all i18n behavior.
