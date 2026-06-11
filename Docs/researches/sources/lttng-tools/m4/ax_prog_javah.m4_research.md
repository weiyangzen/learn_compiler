# Research: sources/lttng-tools/m4/ax_prog_javah.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_prog_javah.m4`
Purpose: finds `javah` and adjusts `CPPFLAGS` so `<jni.h>` can preprocess. Symbols/config: `AX_PROG_JAVAH`, helper `_ACJAVAH_FOLLOW_SYMLINKS`, `JAVAH`. Depends on `AC_CANONICAL_BUILD`, `AC_PROG_CPP`, `javah`, and JDK include layout heuristics. Integration role: legacy JNI header-generator support. Risks/study notes: `javah` is removed from modern JDKs, so this path is legacy-sensitive.
