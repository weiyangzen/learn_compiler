# Research: sources/lttng-ust/src/lib/lttng-ust/events.h

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/events.h`
Internal umbrella header declaring core event/session/channel/enabler/notifier/context/ABI functions. It is the main integration surface between UST subsystems such as session management, bytecode linking, counters, probe lists, and app contexts; study note: many functions are hidden-visibility internal APIs rather than stable public entry points.
