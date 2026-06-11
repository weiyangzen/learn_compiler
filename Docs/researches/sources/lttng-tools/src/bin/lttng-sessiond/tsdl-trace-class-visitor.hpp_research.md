# Research: sources/lttng-tools/src/bin/lttng-sessiond/tsdl-trace-class-visitor.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/tsdl-trace-class-visitor.hpp`
Declares the TSDL-producing visitor and `details::type_overrider`, which maps original type object addresses to sanitized replacement types. Integration role: interface used by metadata generation code to append coherent TSDL fragments incrementally. Study note: the visitor is stateful and explicitly single-trace-class-use because it carries current trace/stream/event context for field-location resolution.
