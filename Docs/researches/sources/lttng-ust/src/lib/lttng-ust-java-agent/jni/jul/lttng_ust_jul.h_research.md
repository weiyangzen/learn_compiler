# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/jul/lttng_ust_jul.h

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/jul/lttng_ust_jul.h`
Tracepoint-provider definition for JUL-emitted events. It fixes the event schema (`msg`, `logger_name`, source class/method, `millis`, `log_level`, `thread_id`) that the JNI bridge writes into CTF; study note: provider/event names are ABI-significant for tooling and filters.
