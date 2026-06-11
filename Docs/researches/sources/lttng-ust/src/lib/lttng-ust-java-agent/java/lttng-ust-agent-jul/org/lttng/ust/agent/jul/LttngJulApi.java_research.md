# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/org/lttng/ust/agent/jul/LttngJulApi.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/org/lttng/ust/agent/jul/LttngJulApi.java`
JNI declarations for JUL trace emission, with and without serialized application context arrays. It couples Java handler code to `lttng_ust_jul.c`; study note: the no-context method is retained as a deprecated compatibility entry point.
