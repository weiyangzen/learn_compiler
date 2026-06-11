# Research: sources/lttng-ust/src/lib/lttng-ust-java/Makefile.am

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java/Makefile.am`
Build rules for the generic Java tracepoint jar and its JNI library. Important configuration includes generated JNI headers, `.build` as `JAVAROOT`, and `javah` vs `javac -h` handling; study note: the jar only packages the Java facade class, while native tracepoint definitions live in the shared library.
