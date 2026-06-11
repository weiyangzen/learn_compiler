# Research: sources/lttng-tools/tests/regression/ust/java-log4j/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/java-log4j/Makefile.am`
- Purpose: packages the Log4j Java test app and its driver script.
- Important symbols/configuration: `TEST_JAVA_LOG4J_AGENT` gates Java compilation/distribution; standard copy and `.class` cleanup hooks.
- Dependencies/integration: Java-agent feature-gated Automake manifest.
- Risks/study notes: no runtime logic here beyond packaging.
