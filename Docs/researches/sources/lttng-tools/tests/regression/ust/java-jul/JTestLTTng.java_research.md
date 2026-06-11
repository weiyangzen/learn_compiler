# Research: sources/lttng-tools/tests/regression/ust/java-jul/JTestLTTng.java

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/java-jul/JTestLTTng.java`
- Purpose: small Java JUL application that emits logger events through the LTTng JUL agent.
- Important symbols: attaches `LttngLogHandler` to loggers `JTestLTTng` and `JTestLTTng2`; optional CLI args enable `finest` and second-logger events; handler is explicitly `close()`d.
- Dependencies/integration: depends on `org.lttng.ust.agent.jul.LttngLogHandler` and JUL logger levels.
- Risks/study notes: explicit `close()` is important because agent shutdown/socket cleanup is part of the runtime contract the comments call out.
