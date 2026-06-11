# Research: sources/lttng-tools/m4/ax_try_compile_java.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_try_compile_java.m4`
Purpose: compiles a caller-provided Java snippet, optionally importing one class. Symbols/config: `AX_TRY_COMPILE_JAVA`, alias `AC_TRY_COMPILE_JAVA`. Depends on `AX_PROG_JAVAC`, `JAVACFLAGS`, temp `Test.java`. Integration role: primitive used by higher-level Java class/tool checks. Risks/study notes: leaves temp files on success by design for inspection; error path conditionally removes them.
