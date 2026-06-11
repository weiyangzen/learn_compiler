# Research: sources/lttng-tools/src/common/location.cpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/location.cpp`
- Purpose: owns `lttng_trace_archive_location` objects for trace rotation/archive destinations, supporting local and relay-backed locations with refcounted lifetime management.
- Important symbols: factory helpers `lttng_trace_archive_location_local_create` / `_relay_create`, refcount API `get`/`put`, binary codec `lttng_trace_archive_location_create_from_buffer` and `lttng_trace_archive_location_serialize`, plus typed getters for local path and relay host/ports/protocol/path.
- Dependencies/integration: relies on `lttng/location-internal.hpp` comm structs and `urcu_ref`; consumed by MI output and likely rotation/session-management code to move archive destinations across process boundaries.
- Risks/study notes: deserialization trusts header lengths after only basic view validation and NUL checks; unknown `type` is a hard failure; object destruction is type-switched, so enum/schema drift would be ABI-sensitive.
