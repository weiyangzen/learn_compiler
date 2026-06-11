# Research: sources/lttng-tools/tests/unit/test_notification.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_notification.cpp`
- Purpose: tests notification-related object APIs, especially buffer-usage conditions and trigger creation.
- Important symbols: `lttng_condition_buffer_usage_*_set/get_*`, `lttng_condition_buffer_usage_low/high_create()`, `lttng_trigger_create()`, `NUM_TESTS 180`.
- Dependencies: action/notify, condition, domain, notification, and trigger public headers.
- Integration role: validates condition state machines: unset vs set, invalid inputs, mutual exclusion between ratio and byte thresholds, and domain/session/channel naming fields.
- Risks/study notes: this is object-API validation only; it does not test actual notification delivery, runtime evaluation, or trigger execution against live sessions.
