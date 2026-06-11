# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/common/Makefile.am

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/jni/common/Makefile.am`
Build rules for `liblttng-ust-context-jni.la`, the common JNI/context-provider bridge. Dependencies are JNI headers plus `liblttng-ust.la`; study note: the generated `org_lttng_ust_agent_context_LttngContextApi.h` is treated as `nodist` source.
