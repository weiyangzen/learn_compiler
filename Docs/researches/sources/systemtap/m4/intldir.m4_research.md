# Research: sources/systemtap/m4/intldir.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/intldir.m4`
Purpose: marker macro `AM_GNU_GETTEXT_INTL_SUBDIR` tells gettext logic that an `intl/` directory is available. Important symbols: empty `AC_DEFUN`. Dependencies: Autoconf only. Integration role: feature flag for bundled intl selection. Risks/study notes: behavior is entirely by presence; easy to miss because it has no body.
