# Research: sources/lttng-tools/include/lttng/endpoint-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/endpoint-internal.hpp`
Purpose: internal definition of concrete endpoint types behind the opaque public endpoint API. Important symbols: `enum lttng_endpoint_type` with default sessiond notification/command endpoints, and concrete `struct lttng_endpoint { type; }`. Dependencies: public endpoint header and common macros. Integration role: gives internal code a discriminant for routing notification-channel creation and error-query execution. Risks/study notes: only two endpoint types are visible here, so endpoint extensibility is enum-driven and likely protocol-coupled.
