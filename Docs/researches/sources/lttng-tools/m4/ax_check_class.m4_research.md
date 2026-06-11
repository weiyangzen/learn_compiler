# Research: sources/lttng-tools/m4/ax_check_class.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_check_class.m4`
Purpose: checks whether a Java class is resolvable on the configured classpath. Symbols/config: `AX_CHECK_CLASS`, alias `AC_CHECK_CLASS`, dynamic cache variables `ac_cv_class_*`, `HAVE_*`, `HAVE_LAST_CLASS`. Depends on `AX_PROG_JAVA` and `AX_TRY_COMPILE_JAVA`. Integration role: feature-gates Java-dependent build steps. Risks/study notes: heavily depends on `CLASSPATH`; uses `eval` and dynamic shell variable construction, which is hard to audit and easy to break.
