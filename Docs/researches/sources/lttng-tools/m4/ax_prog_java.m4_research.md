# Research: sources/lttng-tools/m4/ax_prog_java.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_prog_java.m4`
Purpose: finds a Java VM and verifies it works. Symbols/config: `AX_PROG_JAVA`, alias `AC_PROG_JAVA`, candidate list `kaffe java`, `JAVA`. Depends on `AX_PROG_JAVAC` and `AX_PROG_JAVA_WORKS`. Integration role: runtime half of the Java toolchain detection set. Risks/study notes: candidate list is dated; behavior still depends on `CLASSPATH`.
