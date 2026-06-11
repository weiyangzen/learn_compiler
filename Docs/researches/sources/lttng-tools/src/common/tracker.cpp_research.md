# Research: sources/lttng-tools/src/common/tracker.cpp

Source group: `group-007337-129ebbba69c0`
Grouped report: `Docs/researches/groups/group-007337-129ebbba69c0_research.md`

## `sources/lttng-tools/src/common/tracker.cpp`
- Purpose: creation, validation, serialization, deserialization, hashing, equality, copying, and destruction of process-attribute tracker values.
- Important symbols: packed wire structs `process_attr_tracker_values_comm_header` and `process_attr_tracker_value_comm`; validation helpers `is_virtual_process_attr()` and `is_value_type_name()`; conversion entrypoint `process_attr_value_from_comm()`; collection APIs `lttng_process_attr_values_*`; per-value helpers `process_attr_value_copy/hash/equal/destroy`.
- Dependencies: dynamic pointer arrays, buffer views/buffers, LTTng public enums/errors, sessiond comm integral representation, hashtable hash helpers.
- Integration role: defines the in-memory and on-wire representation of tracker filter values exchanged with other components.
- Risks: GNU `typeof` in macros reduces portability; protocol parsing trusts packed integer fields after only size-based checks; value/domain compatibility rules are strict and reject unsupported combinations, so callers must pass domain/process-attr/value-type consistently.
- Study notes: name-valued entries are the only ones carrying trailing payload bytes; ownership is carefully transferred with `strdup`/destroy hooks, and collection reset cascades through the pointer-array destructor.
