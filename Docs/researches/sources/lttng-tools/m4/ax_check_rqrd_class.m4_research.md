# Research: sources/lttng-tools/m4/ax_check_rqrd_class.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_check_rqrd_class.m4`
Purpose: required-class wrapper that aborts configure if a Java class is missing. Symbols/config: `AX_CHECK_RQRD_CLASS`, alias `AC_CHECK_RQRD_CLASS`, `HAVE_LAST_CLASS`. Depends on `AC_CHECK_CLASS`/`AX_CHECK_CLASS`. Integration role: hard dependency enforcement for Java-based build/runtime pieces. Risks/study notes: failure quality is only as good as `CLASSPATH` and the lower-level compile test.
