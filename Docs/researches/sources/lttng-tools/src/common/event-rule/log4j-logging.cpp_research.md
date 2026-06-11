# Research: sources/lttng-tools/src/common/event-rule/log4j-logging.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/event-rule/log4j-logging.cpp`
Implements the Log4j logging agent event-rule subtype with pattern, optional filter, optional log-level rule, and an internally synthesized agent-side filter string. Key symbols are `generate_agent_filter()`, `lttng_event_rule_log4j_logging_generate_filter_bytecode()`, log-level rule setters/getters, and `generate_lttng_event()` which maps rule semantics onto `lttng_event` loglevel fields. Dependencies include generic event-rule machinery, log-level-rule serialization/comparison/hash helpers, payload support, MI writer output, and `run_as_generate_filter_bytecode()`. Integration role: this file translates user-facing logger name / filter / severity constraints into the concrete bytecode and event metadata expected by the Java logging agent path. Risks/study notes: internal filter synthesis is stateful and appears to overwrite `internal_filter.filter`/`bytecode` without freeing prior contents, so call pattern likely assumes one-shot compilation; wildcard `"*"` intentionally suppresses a `logger_name` clause.
