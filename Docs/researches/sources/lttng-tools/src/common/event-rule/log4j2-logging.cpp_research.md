# Research: sources/lttng-tools/src/common/event-rule/log4j2-logging.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/event-rule/log4j2-logging.cpp`
This is the Log4j2 counterpart to the Log4j rule, with near-identical structure and behavior but distinct type tags and constants such as `LTTNG_LOG4J2_EVENT_RULE_AT_LEAST_AS_SEVERE_AS_OP` and `LTTNG_LOGLEVEL_LOG4J2_ALL`. The important symbols mirror the Log4j file: lifecycle hooks, `generate_agent_filter()`, bytecode generation, payload encode/decode, log-level rule accessors, and `generate_lttng_event()`. Dependencies and integration role are also the same class of control-plane adaptation for an agent-backed logging domain. The main behavioral difference visible here is log-level validation: `log_level_rule_valid()` rejects negative levels, reflecting Log4j2’s stated range assumptions. Study note: because the file is almost a clone, any bugfix in Log4j logic likely needs auditing here too.
