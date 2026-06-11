# Research: sources/lttng-tools/m4/ax_prog_javac.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_prog_javac.m4`
Purpose: finds a Java compiler and verifies it works. Symbols/config: `AX_PROG_JAVAC`, alias `AC_PROG_JAVAC`, compiler list `"gcj -C" guavac jikes javac`, `JAVAC`. Depends on `AX_PROG_JAVAC_WORKS`. Integration role: compile-time half of Java toolchain setup. Risks/study notes: tool list reflects older ecosystems; hard-fails if no compiler is found.
