# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/Makefile.am

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/Makefile.am`
Selects Java agent jars by feature flags: always builds common/all, and conditionally JUL/Log4j/Log4j2 variants. It is the build-time switchboard for logging-framework-specific agent surfaces.
