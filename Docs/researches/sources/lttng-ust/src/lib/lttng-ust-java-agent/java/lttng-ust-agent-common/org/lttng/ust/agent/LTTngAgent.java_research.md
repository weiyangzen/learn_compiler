# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/LTTngAgent.java

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/LTTngAgent.java`
Deprecated singleton convenience wrapper that auto-attaches JUL and Log4j handlers using reflection, without compile-time dependency on log4j classes. Integration role is backward compatibility; risks are mostly reflection-heavy failure handling, silent feature disablement, and broad `IllegalStateException` escalation if post-detection reflective attach/detach unexpectedly fails.
