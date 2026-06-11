# Research: sources/lttng-tools/m4/ax_prog_java_works.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_prog_java_works.m4`
Purpose: compiles and runs a trivial Java program to validate the VM/compiler pair. Symbols/config: `AX_PROG_JAVA_WORKS`, cache `ac_cv_prog_java_works`. Depends on `JAVAC`, `JAVA`, `JAVACFLAGS`, `JAVAFLAGS`, and temporary `Test.java`. Integration role: turns Java detection from presence check into executable sanity check. Risks/study notes: uses legacy `AC_TRY_COMMAND`; writes temporary files in build dir and assumes classpath `.` works.
