# Research: sources/lttng-tools/src/bin/lttng-sessiond/condition-internal.cpp

Source group: `group-007317-f71ce9b8f87d`
Grouped report: `Docs/researches/groups/group-007317-f71ce9b8f87d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/condition-internal.cpp`
Purpose: sessiond-side hashing and copying helpers for `lttng_condition` objects.

Important symbols/configuration: specialized hash functions exist for buffer-usage, session-consumed-size, session-rotation, and event-rule-matches conditions. Hash inputs include condition type and only the fields relevant to identity/comparison, using hashtable utilities like `hash_key_str`, `hash_key_u64`, and `lttng_ht_seed`. `lttng_condition_copy()` performs serialize-then-deserialize cloning through `lttng_payload`.

Dependencies: depends on internal condition subtype layouts, event-rule hashing, payload serialization/deserialization, and GPL hashtable utilities.

Integration role: supports sessiond data structures that need stable condition hashing without pulling GPL hashing helpers into `liblttng-ctl`. It also provides a generic deep-copy path for immutable-ish condition objects.

Risks: hash behavior is field-selective; changes to condition semantics require matching updates here or equality/hash mismatches can appear. Unsupported condition types call `abort()`. Copying via serialization is robust for deep copies but potentially more expensive than manual cloning.

Study notes: good file for understanding which condition fields are treated as identity. The comment explains the licensing split clearly: implementation stays in sessiond specifically to avoid GPL contamination of the control library.
