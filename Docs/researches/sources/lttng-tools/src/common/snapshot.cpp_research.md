# Research: sources/lttng-tools/src/common/snapshot.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/snapshot.cpp`
Implements validation, equality, payload serialization/deserialization, and MI serialization for `lttng_snapshot_output`. Validation checks bounded null-terminated `ctrl_url`, `data_url`, and `name`; equality compares `max_size` plus all strings.
Important symbols are packed internal `lttng_snapshot_output_comm`, `lttng_snapshot_output_serialize()`, `lttng_snapshot_output_create_from_payload()`, and `lttng_snapshot_output_mi_serialize()`. Dependencies include payload APIs and MI writer helpers.
Integration role is moving snapshot output definitions across IPC/storage/UI layers. Risks: strict fixed-size payload assumption in deserialization (`view->buffer.size == sizeof(*comm)`), normalization of “unlimited” `max_size` during MI output, and dependence on `lttng_strncpy` to guarantee terminators.
