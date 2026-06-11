# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/jul/Makefile.am

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/jul/Makefile.am`
Build rules for `liblttng-ust-jul-jni.la`, linking both core UST and the common context JNI library. It depends on generated JUL JNI headers and the JUL tracepoint source/header pair; study note: the context JNI dependency means JUL always emits through the same app-context mechanism as log4j backends.
