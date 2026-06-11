# Research: sources/lttng-tools/src/bin/lttng-sessiond/context-configuration.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/context-configuration.cpp`
- Purpose: implements the typed configuration layer for channel contexts from public `lttng_event_context` input.
- Important symbols: `event_context_type_to_context_configuration_type()` is the full enum mapping; `make_context_configuration_from_event_context()` selects `simple_context_configuration`, `perf_counter_context_configuration`, or `app_context_configuration`.
- Dependencies: public `lttng/event.h` ABI, `common/make-unique.hpp`, and exception helpers.
- Integration role: converts client-facing context requests into durable config objects owned by session configuration instead of manipulating older ad hoc context lists.
- Risks: equality downcasts via `static_cast` and therefore assumes caller compared `context_type` first, which `context_configuration::operator==` does; new `lttng_event_context_type` values must be added in both mapping and factory or they throw.
- Study notes: this file is the concrete bridge from ctl ABI to the newer config object model introduced elsewhere in subset A.
