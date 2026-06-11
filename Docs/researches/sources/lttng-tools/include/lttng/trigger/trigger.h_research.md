# Research: sources/lttng-tools/include/lttng/trigger/trigger.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/trigger/trigger.h`
Public API for constructing, registering, listing, inspecting, and unregistering triggers. Important symbols are the opaque trigger/list types, trigger status enums, owner-UID controls, condition/action/name getters, registration helpers with explicit or automatic names, and list traversal functions. It integrates the higher-level event-condition/action model with sessiond-managed persistent trigger state. Study note: registration semantics are heavily ownership- and permission-sensitive, with root-only UID impersonation and generated-name support.
