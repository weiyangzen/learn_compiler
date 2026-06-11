# Research: sources/lttng-tools/tests/regression/ust/java-log4j/JTestLTTngLog4j.java

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/java-log4j/JTestLTTngLog4j.java`
- Purpose: Log4j 1.x test app that emits logger events through the LTTng Log4j agent.
- Important symbols: creates two loggers, forces both to `Level.ALL` to avoid inherited filtering, configures console logging via `BasicConfigurator`, and attaches `LttngLogAppender`.
- Dependencies/integration: relies on Log4j 1 APIs and `org.lttng.ust.agent.log4j.LttngLogAppender`.
- Risks/study notes: the comment highlights a subtle dependency on external jars/root logger levels; setting `ALL` is deliberate to stabilize agent tests.
