# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/common/lttng_ust_context.h

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/common/lttng_ust_context.h`
Internal header defining the TLS carrier for current JNI context entry/string arrays. Its integration role is to let backend-specific JNI tracepoint code hand data to provider callbacks in `lttng_ust_context.c`; study note: the ABI assumes the TLS points at Java-owned arrays for the duration of one tracepoint call only.
