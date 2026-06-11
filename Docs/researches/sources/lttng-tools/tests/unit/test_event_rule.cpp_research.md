# Research: sources/lttng-tools/tests/unit/test_event_rule.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_event_rule.cpp`
- Purpose: broad unit coverage for `lttng_event_rule` types, including kernel/user tracepoints, syscalls, JUL/Log4j/Log4j2/Python logging, kprobes, uprobes, and log-level validation rules.
- Important symbols: `lttng_event_rule_*_create/set/get`, `lttng_event_rule_serialize()`, `lttng_event_rule_create_from_payload()`, `lttng_event_rule_is_equal()`, `test_event_rule_log_level_generic()`, `NUM_TESTS (244 + UPROBE_NUM_TESTS)`.
- Dependencies: payload/payload-view serializers, loglevel name helpers from `bin/lttng/loglevel.hpp`, kernel/userspace probe location APIs, many internal rule headers, Linux-gated uprobe support.
- Integration role: this is the main compatibility/ABI regression net for event-rule object construction, serialization round-trip, equality, default/unset states, and domain-specific log-level acceptance.
- Risks/study notes: mostly happy-path and status-code checks; serialization correctness is inferred from equality only. There is heavy coupling to internal headers and platform conditionals, so API shape changes ripple here quickly.
