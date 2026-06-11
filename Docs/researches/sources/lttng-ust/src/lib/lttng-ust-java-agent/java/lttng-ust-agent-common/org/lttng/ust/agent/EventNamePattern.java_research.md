# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/EventNamePattern.java

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/EventNamePattern.java`
Encapsulates an original sessiond event name and its compiled regex-like matcher, where bare `*` is wildcard and `\*` / `\\` are literal escapes. Equality/hash are intentionally based only on the original string, not `Pattern`, which is important for refcount map behavior.
