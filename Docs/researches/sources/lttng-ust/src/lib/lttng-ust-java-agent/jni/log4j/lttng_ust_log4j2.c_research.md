# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j2.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/lttng_ust_log4j2.c`
JNI bridge for Log4j 2.x plus log4j1-compat mode. Important symbols are the exact loglevel maps, `loglevel_2x_to_1x()`, and the `log4j1Compat` switch deciding between `lttng_log4j:event` and `lttng_log4j2:event`; risk/study note: nonstandard log4j2 levels are bucketed to the nearest standard log4j1 level for compatibility, which loses precision.
