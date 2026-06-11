# Research: sources/lttng-tools/src/common/event-rule/kernel-uprobe.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/event-rule/kernel-uprobe.cpp`
Defines the kernel uprobe event-rule subtype, pairing an event name with a `lttng_userspace_probe_location`. Important pieces are `userspace_probe_set_location()`, the auto-name helper `set_event_rule_event_name_from_location()`, payload encode/decode, MI serialization, and conversion to `LTTNG_EVENT_USERSPACE_PROBE` through `lttng_event_rule_kernel_uprobe_generate_lttng_event()`. It depends on userspace probe location internals, payload helpers, `fmt::format`, and the generic event-rule callback table. Its integration role is more structural than filter-driven: filter/exclusion hooks explicitly report unsupported, while the probe location is the key ABI-relevant payload. Risks/study notes: the default event name is derived from location but can later be overwritten from payload, so equality/hash include both name and location; repeated callers should note that location is copied, not shared.
