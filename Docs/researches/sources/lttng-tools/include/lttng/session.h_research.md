# Research: sources/lttng-tools/include/lttng/session.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/session.h`
Primary public session-management API and session summary struct. It defines `lttng_session`, creation/destruction/listing functions, modern `lttng_create_session_ext()`, legacy create/destroy variants, creation-time and trace-format queries, and shared-memory path override APIs. Integration role is central orchestration of sessions and compatibility with both old and new creation models. Risks include ABI sensitivity of `struct lttng_session`, many deprecated entry points, and behavior differences between blocking/non-blocking destruction helpers.
