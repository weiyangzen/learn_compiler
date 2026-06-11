# Research: sources/lttng-tools/src/common/event-rule/kernel-kprobe.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/event-rule/kernel-kprobe.cpp`
- Purpose: concrete kernel kprobe event-rule implementation backed by a probe location object and optional instrumentation-site mode.
- Important symbols: validation/serialization/equality/hash/MI functions; `lttng_event_rule_kernel_kprobe_create`, `create_from_payload`, `get_location`, `set/get_event_name`, `set/get_instrumentation_site`; helper `set_event_rule_event_name_from_location()` synthesizes default event names from symbol+offset or address.
- Dependencies/integration/risks: integrates with `lttng_kernel_probe_location` serialization and `lttng_event` generation; filter/exclusion support is intentionally absent; payload parsing validates instrumentation-site enum values; name truncation when generating legacy `lttng_event` is logged and treated as failure.
