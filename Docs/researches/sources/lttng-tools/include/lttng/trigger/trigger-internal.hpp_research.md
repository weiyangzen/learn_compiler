# Research: sources/lttng-tools/include/lttng/trigger/trigger-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/trigger/trigger-internal.hpp`
Internal trigger implementation and serialization layer. `lttng_trigger` holds refcount, condition, action, optional name, owner credentials, optional tracer token, registration/hidden flags, and a mutex protecting concurrent execution vs unregister; companion types manage trigger arrays and packed wire representations. It depends on many internal subsystems (actions, conditions, event rules, credentials, MI output, bytecode generation), making it a core orchestration object. Risks are concurrency, ownership/refcounting, and keeping “hidden” internal triggers invisible to external clients while preserving copied state correctly.
