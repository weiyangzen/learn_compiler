# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j.c`
JNI bridge for Log4j 1.x, structurally parallel to the JUL bridge but with location and thread metadata. It stores app-context arrays in TLS, emits `lttng_log4j:event`, then releases JNI resources; risk/study note: the “deprecated” no-context entry point remains exported for older Java-side callers.
