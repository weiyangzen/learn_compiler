# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j2_tp.h

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j2_tp.h`
Tracepoint-provider definition for native Log4j 2 events, preserving log4j2 integer levels. It defines the CTF field layout consumed by tooling and by compatibility decisions in the JNI bridge; study note: this provider exists specifically to avoid forcing all log4j2 users through log4j1 level semantics.
