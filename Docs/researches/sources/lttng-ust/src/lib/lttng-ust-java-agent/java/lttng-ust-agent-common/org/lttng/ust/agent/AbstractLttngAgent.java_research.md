# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/AbstractLttngAgent.java

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/AbstractLttngAgent.java`
Base agent implementation coordinating registered handlers, enabled event-pattern refcounts, enabled app contexts, and two sessiond TCP client threads (root/user). Key symbols are `enabledPatterns`, `enabledEventNamesCache`, `enabledAppContexts`, `registerHandler()/unregisterHandler()`, `eventEnabled()/eventDisabled()`, and lazy `init()/dispose()`. Risks/study points: locking is mixed (`synchronized`, `ConcurrentHashMap`, `ReentrantLock`), cache invalidation is manual, and thread lifecycle is tied to handler count rather than explicit process lifetime.
