# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/org/lttng/ust/agent/jul/LttngJulAgent.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-jul/org/lttng/ust/agent/jul/LttngJulAgent.java`
JUL-specific `AbstractLttngAgent` that enumerates accessible logger names by traversing `LogManager` and checking handler inheritance. Its integration role is sessiond-facing event discovery for the JUL domain; risk/study note: “available” means “has an `LttngLogHandler` somewhere in the logger ancestry,” not “currently emitting.”
