# Research: sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/filter/FilterChangeNotifier.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java-agent/java/lttng-ust-agent-common/org/lttng/ust/agent/filter/FilterChangeNotifier.java`
Singleton refcounting hub for enabled `EventRule`s and `IFilterChangeListener`s. It integrates agent session state with application callbacks, coalescing duplicate rules across sessions; risk/study note: callbacks run synchronously under `synchronized` methods, so slow or re-entrant listeners can stall state propagation.
