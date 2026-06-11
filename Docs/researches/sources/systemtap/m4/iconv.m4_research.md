# Research: sources/systemtap/m4/iconv.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/iconv.m4`
Purpose: detects `iconv`, link flags, ABI signature, and several known runtime bugs. Important symbols: `AM_ICONV_LINKFLAGS_BODY`, `AM_ICONV_LINK`, `AM_ICONV`, `LIBICONV`, `LTLIBICONV`, `ICONV_CONST`, `HAVE_ICONV`, cache vars `am_cv_func_iconv*`. Dependencies: `AC_LIB_LINKFLAGS_BODY([iconv])`, host triplet, runnable iconv tests. Integration role: supplies charset-conversion support to gettext/intl and config header ABI fixes. Risks/study notes: runtime probes are comprehensive but cross-compilation falls back to guesses; the `iconv` prototype difference is ABI-relevant for any caller headers.
