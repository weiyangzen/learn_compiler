# Research: sources/systemtap/m4/uintmax_t.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/uintmax_t.m4`
Purpose: `gl_AC_TYPE_UINTMAX_T` defines `uintmax_t` if neither `<stdint.h>` nor `<inttypes.h>` provide it. Important symbols: fallback typedef macro `uintmax_t`, `HAVE_UINTMAX_T`. Dependencies: header probes plus `AC_TYPE_UNSIGNED_LONG_LONG_INT`. Integration role: integer portability backstop for intl and related code. Risks/study notes: defining a fundamental typedef in `config.h` is invasive; consumers must include order carefully.
