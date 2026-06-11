# Research: sources/lttng-tools/tests/regression/tools/notification/notification.cpp

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/notification/notification.cpp`
- Purpose: large TAP-based regression suite for notification triggers, subscriptions, filters, exclusions, capture descriptors, kprobes/uprobes/syscalls, and buffer-usage behavior.
- Important symbols: field validators (`validate_*`), capture descriptors (`generate_capture_descr`, `generate_blob_capture_descr`), trigger builders (`create_tracepoint_event_rule_trigger`, `register_buffer_usage_notify_trigger`), notification readers, and scenario dispatch in `main()`.
- Dependencies: broad `liblttng-ctl` trigger/condition/evaluation APIs, test applications, named-pipe testpoints, TAP, and optional kernel instrumentation.
- Integration role: central executable testbed for notification subsystem semantics and captured-field ABI.
- Risks: very stateful globals (`app_pid`, `app_state_file`, pipe arg indices); expected payload values are tightly coupled to `gen-ust-events`/kernel test generators; many tests are timing-sensitive due to asynchronous notification delivery.
- Study note: `test_capture_base_fields` and `test_capture_blob_fields` are the best compact map of what capture/evaluation types the suite expects.
