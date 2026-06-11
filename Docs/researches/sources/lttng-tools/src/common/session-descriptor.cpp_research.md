# Research: sources/lttng-tools/src/common/session-descriptor.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/session-descriptor.cpp`
- Purpose: implements creation, serialization, deserialization, mutation, and default-output logic for regular, snapshot, and live `lttng_session_descriptor` objects.
- Important symbols: descriptor structs for base/snapshot/live forms, URI helpers `uri_copy()` / `uri_from_path()`, constructors like `lttng_session_descriptor_*_create()`, serialization APIs `lttng_session_descriptor_serialize()` / `create_from_buffer()`, accessors/setters, `lttng_session_descriptor_set_default_output()`, and `lttng_session_descriptor_assign()`.
- Dependencies: defaults/error/macros/URI parsing, internal/public session-descriptor headers, `lttng_uri`, and time formatting.
- Integration role: this is the structured session-configuration object passed around before session creation and across serialization boundaries.
- Risks/study notes: serialized descriptor headers use raw packed fields and embedded URIs, so layout/enum stability matters; deserialization is defensive about null-terminated names and URI counts; `lttng_session_descriptor_assign()` appears to copy network URIs from `dst` instead of `src`, which looks like a real assignment bug in the network-output case.
