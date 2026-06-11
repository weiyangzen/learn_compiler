# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/jul/lttng_ust_jul.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/jul/lttng_ust_jul.c`
JNI bridge for JUL events. It converts Java strings/byte arrays to native pointers, temporarily stores context arrays in TLS, calls `lttng_ust_tracepoint(lttng_jul, event, ...)`, then clears TLS and releases JNI resources; risk/study note: all JNI string/array accesses assume success and do not guard against NULL returns from the JVM.
