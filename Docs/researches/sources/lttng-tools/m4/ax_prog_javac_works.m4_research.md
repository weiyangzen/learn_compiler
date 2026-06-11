# Research: sources/lttng-tools/m4/ax_prog_javac_works.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_prog_javac_works.m4`
Purpose: sanity-checks the chosen Java compiler by compiling a trivial class. Symbols/config: `AX_PROG_JAVAC_WORKS`, cache `ac_cv_prog_javac_works`. Depends on `JAVAC`, `JAVACFLAGS`, and temp `Test.java`. Integration role: prevents later Java macro failures from a broken compiler choice. Risks/study notes: only checks compile, not runtime compatibility.
