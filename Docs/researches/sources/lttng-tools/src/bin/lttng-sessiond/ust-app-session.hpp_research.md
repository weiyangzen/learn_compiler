# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-session.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-session.hpp`
Declares `app_session`, exposing identity derivation, trace-class lookup, flush, channel lookup, and the main persistent fields for app-local tracing state. Integration role: core UST session object tying together app credentials, buffer mode, channel map, consumer output, SHM paths, and objd-registry token. Study note: `get_identifier()` derives ABI/allocation policy from `bits_per_long` and `buffer_type` with assertions, so invalid combinations are treated as programmer errors rather than runtime conditions.
