# Research: sources/lttng-tools/src/common/event-rule/jul-logging.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/event-rule/jul-logging.cpp`
- Purpose: concrete event-rule subtype for `java.util.logging` agent events, including pattern/filter/log-level management and agent-filter bytecode generation.
- Important symbols: lifecycle/dispatch functions `*_validate`, `*_serialize`, `*_is_equal`, `*_hash`, `*_generate_lttng_event`, `*_mi_serialize`; setters/getters for name pattern, filter, and log-level rule; helper `generate_agent_filter()`.
- Dependencies/integration/risks: integrates with agent-side filtering by rewriting user filter + logger name + JUL log-level rule into an internal filter string and compiling it with `run_as_generate_filter_bytecode`; pattern is normalized as a glob and defaults to `"*"`; empty filter strings are rejected, and internal filter state is mutable cached state on the rule object.
