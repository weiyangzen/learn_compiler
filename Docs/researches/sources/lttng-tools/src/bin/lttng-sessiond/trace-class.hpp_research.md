# Research: sources/lttng-tools/src/bin/lttng-sessiond/trace-class.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/trace-class.hpp`
Defines the top-level trace metadata model: ABI description, templated `environment_field`, abstract `trace_class`, and visitor interfaces for hierarchy and environment traversal. Important symbols are `abi`, `uuid`, `packet_header()`, and `_accept_on_clock_classes/_accept_on_stream_classes()`. Integration role: central abstraction feeding TSDL serialization and any trace-format-specific backends. Risk/study note: field/type classes are only forward-declared here, so semantics depend on the broader metadata model.
