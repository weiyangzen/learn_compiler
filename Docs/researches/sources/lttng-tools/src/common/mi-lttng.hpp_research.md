# Research: sources/lttng-tools/src/common/mi-lttng.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/mi-lttng.hpp`
- Purpose: public/common declaration surface for LTTng “machine interface” output, centered on `mi_writer` plus a very large catalog of XML/MI element names and serializers for sessions, domains, channels, events, snapshots, rotations, triggers, and error-query results.
- Important symbols: `mi_writer`, `mi_lttng_version_data`, `mi_lttng_error_query_callbacks`, string constants like `mi_lttng_element_*`, conversion helpers like `mi_lttng_loglevel_string()`, and writer lifecycle/helpers such as `mi_lttng_writer_create()`, `*_open_element()`, `*_write_element_*()`.
- Dependencies: `session-config.hpp`, error/exception/macro helpers, `lttng/lttng.h`, and many opaque LTTng ABI structs (`lttng_session`, `lttng_event`, `lttng_rotation_schedule`, `lttng_trace_archive_location`, etc.).
- Integration role: this is the contract other CLI/session tooling code uses to emit structured MI output; the exported constants also define the stable tag vocabulary consumers parse against.
- Risks/study notes: the API is stateful and manually paired (`open`/`close`, `is_open` booleans), so misuse can produce malformed output; this header is ABI-sensitive because it exposes exported symbols and raw structs; the `mi_writer_uptr` RAII alias throws on destroy failure, which is convenient in C++ callers but notable in error paths.
