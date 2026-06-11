# Research: sources/lttng-tools/src/common/event-rule/kernel-syscall.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/event-rule/kernel-syscall.cpp`
- Purpose: concrete kernel syscall event-rule implementation with name pattern, optional filter expression, and emission-site selection (`entry`, `exit`, or both).
- Important symbols: creation/validation/serialization/equality/hash/MI/generate-event functions; setters/getters for pattern and filter; `lttng_event_rule_kernel_syscall_get_emission_site()` and `_emission_site_str()`.
- Dependencies/integration/risks: uses `run_as_generate_filter_bytecode` to compile only the user filter, unlike agent rules that synthesize an internal filter; pattern defaults to `"*"` and is glob-normalized; emission site is serialized as raw enum value and must stay in sync across protocol endpoints.
