# Research: sources/lttng-tools/include/lttng/event-rule/event-rule-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/event-rule-internal.hpp`
Purpose: core polymorphic infrastructure for all event-rule types. Important symbols: callback typedefs for validate/serialize/equal/destroy/filter-bytecode/exclusions/hash/generate-event/MI; base `struct lttng_event_rule` with refcount and vtable; wire-format header; helpers for lifecycle, serialization, hashing, domain lookup, filter access, exclusion generation, and compatibility `lttng_event` generation. Dependencies: credentials, sessiond comm, public event-rule/event/domain/event APIs, URCU refcounting, C++ `std::hash` support. Integration role: central abstraction layer letting many specific rule types plug into a common trigger/sessiond pipeline. Risks/study notes: filter handling distinguishes internal vs user-facing expressions, especially for agent domains; refcounted polymorphism plus C/C++ interop means ABI discipline matters.
