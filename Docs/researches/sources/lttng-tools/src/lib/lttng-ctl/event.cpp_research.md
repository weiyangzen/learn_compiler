# Research: sources/lttng-tools/src/lib/lttng-ctl/event.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/event.cpp`
- Purpose: allocation/destruction helpers and accessors for `lttng_event` and its “extended” payload.
- Key symbols: `lttng_event_create()/destroy()` manage `lttng_event_extended`; getters expose filter expression, exclusions, and userspace probe location; setter `lttng_event_set_userspace_probe_location()` transfers ownership after destroying any existing probe location.
- Dependencies/integration: depends on `lttng/event-internal.hpp`, `lttng/userspace-probe-internal.hpp`, and negative `LTTNG_ERR_*` return conventions.
- Risks/study notes: several getters tolerate `extended.ptr == nullptr` because the base struct is reused elsewhere; ownership rules are important because probe locations are destroyed/replaced in-place.
