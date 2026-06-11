# Research: sources/lttng-tools/src/common/trigger.cpp

Source group: `group-007337-129ebbba69c0`
Grouped report: `Docs/researches/groups/group-007337-129ebbba69c0_research.md`

## `sources/lttng-tools/src/common/trigger.cpp`
- Purpose: lifecycle, reference counting, serialization, MI export, copying, registration state, and bytecode generation for triggers and trigger collections.
- Important symbols: `lttng_trigger_create/validate/destroy/get/put`; payload round-trip via `lttng_trigger_create_from_payload()` and `lttng_trigger_serialize()`; collection APIs `lttng_triggers_*`; ownership/credential helpers; domain restriction query; `lttng_trigger_generate_bytecode()`; MI serializers.
- Dependencies: condition/action internal APIs, credentials, optional values, dynamic arrays, payload views, pthread mutexes, URCU refs, MI writer, error-query callbacks.
- Integration role: central orchestration object connecting a condition, an action, credentials, hidden/registered state, and optional tracer bytecode requirements.
- Risks: concurrency is partially manual; `registered` requires external locking discipline and misuse is guarded only by assertions; `lttng_triggers_mi_serialize()` sorts with `qsort(..., count, ...)` even though anonymous triggers are skipped and only a smaller array may be populated, which looks like a likely bug; many parse/serialize paths treat malformed lengths as corruption and fail hard.
- Study notes: copy is implemented by serializing/deserializing condition and action separately, not by shallow duplication; hidden triggers are intentionally filtered out from MI output and removable from collections.
