# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/utils/LttngUstAgentLogger.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/utils/LttngUstAgentLogger.java`
Tiny debug logger gated by `LTTNG_UST_DEBUG` presence at class initialization time. It provides optional stderr diagnostics for Java agent internals; study note: enabling/disabling after class load has no effect because `LOGGING_ENABLED` is static final.
