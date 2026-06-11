# Research: sources/lttng-tools/src/common/event-rule/kernel-tracepoint.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/event-rule/kernel-tracepoint.cpp`
Implements the `LTTNG_EVENT_RULE_TYPE_KERNEL_TRACEPOINT` specialization of the generic event-rule vtable. Core symbols are the lifecycle hooks (`*_destroy`, `*_validate`, `*_serialize`, `*_is_equal`, `*_hash`, `*_mi_serialize`, `*_generate_lttng_event`), payload reconstruction via `lttng_event_rule_kernel_tracepoint_create_from_payload()`, and the public setters/getters for `pattern` and `filter_expression`. Dependencies are the generic event-rule internals, payload/buffer helpers, `run_as_generate_filter_bytecode()`, MI writer support, and glob normalization through `strutils_normalize_star_glob_pattern()`. Integration-wise, this is the kernel tracepoint bridge from high-level rule objects to serialized control-plane payloads and finally to plain `lttng_event` objects used by the lower tracing stack. Risks/study notes: validation only requires a pattern, bytecode generation mutates `internal_filter.bytecode` without clearing any prior value, and serialization/deserialization rely on exact NUL-terminated strings and matching struct layout.
