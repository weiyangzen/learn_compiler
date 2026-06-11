# Research: sources/systemtap/m4/longlong.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/longlong.m4`
Purpose: faster/safer checks for `long long int` and `unsigned long long int`, with a shared runtime snippet `_AC_TYPE_LONG_LONG_SNIPPET`. Important symbols: `HAVE_LONG_LONG_INT`, `HAVE_UNSIGNED_LONG_LONG_INT`, cache vars `ac_cv_type_*`. Dependencies: C99 support level, compile/link/run tests. Integration role: integer portability layer used by type macros and intl code. Risks/study notes: deliberately rejects “works but only 32-bit” implementations; runtime shift/division tests are ABI-significant.
