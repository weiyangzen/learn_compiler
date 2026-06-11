# Research: sources/lttng-ust/m4/ax_check_class.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_check_class.m4`
Purpose: Java configure helper that tests whether a named class is available on `CLASSPATH`. It requires `AX_PROG_JAVA`, normalizes class names into cache/`HAVE_*` variables, and delegates compilation to `AX_TRY_COMPILE_JAVA`. Integration role is optional Java feature gating. Risks: the macro uses layered `eval` and dynamic cache variable names, so it is hard to audit and sensitive to shell quoting.
