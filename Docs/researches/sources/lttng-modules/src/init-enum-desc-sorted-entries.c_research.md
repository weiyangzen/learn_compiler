# Research: sources/lttng-modules/src/init-enum-desc-sorted-entries.c

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/src/init-enum-desc-sorted-entries.c`
Purpose: initializes `lttng_kernel_enum_desc::sorted_entries` recursively across types, events, and probe descriptors. Important symbols: `init_type_enum_desc_sorted_entries()`, `init_event_desc_enum_desc_sorted_entries()`, `init_probe_desc_enum_desc_sorted_entries()`, helper `comp_enum_entries()`, and the four-step `init_enum_type_desc_sorted_entries()` flow that copies entries, resolves auto values, sorts by `string`, and flags `is_first_in_group`. Dependencies/integration: depends on `lttng/events*.h` type graph and Linux `sort()`; likely prepares enum metadata for later lookup/serialization. Risks/study notes: initialization is guarded only by checking whether `sorted_entries[0].string` is already set, so concurrent first-use would need external serialization.
