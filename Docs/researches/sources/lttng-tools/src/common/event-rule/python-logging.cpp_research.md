# Research: sources/lttng-tools/src/common/event-rule/python-logging.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/event-rule/python-logging.cpp`
Implements Python logging event rules with pattern, optional filter, optional log-level rule, synthesized internal filter, and conversion to a plain `lttng_event`. The notable symbols are again `generate_agent_filter()`, bytecode generation, log-level setters/getters, payload encode/decode, and MI serialization; the Python-specific severity comparison uses `>=` directly for “at least as severe as”. Dependencies are the generic event-rule base, log-level-rule helpers, payload helpers, MI writer code, and `run_as_generate_filter_bytecode()`. Integration-wise, this is the Python agent analogue of the Java logging rule files, turning logger-name and severity constraints into filter bytecode and event metadata. Risks/study notes: log-level validation is intentionally permissive, reflecting Python’s custom-level behavior; repeated bytecode generation appears to reuse mutable internal storage without explicit cleanup.
