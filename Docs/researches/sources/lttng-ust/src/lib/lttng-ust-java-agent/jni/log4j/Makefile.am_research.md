# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/Makefile.am

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/log4j/Makefile.am`
Shared JNI library build for Log4j 1.x and 2.x backends. Feature flags decide whether `lttng_ust_log4j.c` and/or `lttng_ust_log4j2.c` plus their generated headers are included; study note: both backends share one `.la`, so schema compatibility is handled in code rather than via separate DSOs.
