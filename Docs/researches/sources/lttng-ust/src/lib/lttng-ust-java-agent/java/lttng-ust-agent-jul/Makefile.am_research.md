# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/Makefile.am

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/Makefile.am`
Automake rules for the JUL Java agent jar and JNI header generation. Key configuration is the dependency on `lttng-ust-agent-common.jar`, jar symlink management, and the `javah` vs `javac -h` branch; study note: JNI header output lands in `../../jni/jul`.
