# Research: sources/systemtap/m4/stdint_h.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/stdint_h.m4`
Purpose: `gl_AC_HEADER_STDINT_H` checks whether `<stdint.h>` is usable with `<sys/types.h>` and provides `uintmax_t`. Important symbols: `HAVE_STDINT_H_WITH_UINTMAX`, cache var `gl_cv_header_stdint_h`. Dependencies: compile test only. Integration role: foundational integer-header capability used by later type macros. Risks/study notes: same pattern as `inttypes_h.m4`; “has header” is narrower than “all stdint semantics are correct.”
