# Research: sources/lttng-tools/tests/regression/ust/java-log4j2/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/java-log4j2/Makefile.am`
- Purpose: packages the Log4j2 Java app, its two XML configs, and two domain-specific driver scripts.
- Important symbols/configuration: `TEST_JAVA_LOG4J2_AGENT` gates Java compilation; both `domain-log4j.xml` and `domain-log4j2.xml` are distributed.
- Dependencies/integration: supports testing the same Java app against two different agent domains via different configs.
- Risks/study notes: no compiled native logic, but the config files are essential runtime inputs.
