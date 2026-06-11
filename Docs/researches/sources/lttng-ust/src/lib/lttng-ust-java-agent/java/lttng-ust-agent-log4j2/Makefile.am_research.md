# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/Makefile.am

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-log4j2/Makefile.am`
Automake rules for the Log4j 2.x jar, including the `PluginProcessor` annotation processor and packaging of `META-INF` plugin metadata. JNI header generation still targets the shared `jni/log4j` tree; study note: `clean-local` removes generated `META-INF`, which is required for runtime plugin discovery.
