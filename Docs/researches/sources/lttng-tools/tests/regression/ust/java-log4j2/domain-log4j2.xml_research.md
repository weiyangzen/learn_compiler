# Research: sources/lttng-tools/tests/regression/ust/java-log4j2/domain-log4j2.xml

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/java-log4j2/domain-log4j2.xml`
- Purpose: same structure as `domain-log4j.xml`, but the `Lttng` appender targets domain `LOG4J2`.
- Important symbols/configuration: only the `domain="LOG4J2"` change differentiates agent routing semantics.
- Dependencies/integration: paired with the same Java app to verify domain-specific agent behavior.
- Risks/study notes: useful contrast file when studying how the agent selects tracing domains from logging configuration.
