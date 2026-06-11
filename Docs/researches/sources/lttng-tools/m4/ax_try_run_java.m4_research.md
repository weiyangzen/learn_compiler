# Research: sources/lttng-tools/m4/ax_try_run_java.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_try_run_java.m4`
Purpose: compiles and runs a caller-provided Java snippet. Symbols/config: `AX_TRY_RUN_JAVA`, alias `AC_TRY_RUN_JAVA`. Depends on `AX_PROG_JAVAC`, `AX_PROG_JAVA`, temp `Test.java`. Integration role: runtime-capability probe for Java macros. Risks/study notes: generated source uses `include $1;` rather than `import $1;`, which looks suspicious and is worth verifying if this macro is actually used.
