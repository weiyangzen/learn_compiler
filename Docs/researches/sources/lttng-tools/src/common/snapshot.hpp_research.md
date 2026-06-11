# Research: sources/lttng-tools/src/common/snapshot.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/snapshot.hpp`
Declares the snapshot-output helpers implemented in `snapshot.cpp`. It bridges opaque types like `lttng_payload_view`, `lttng_payload`, `lttng_snapshot_output`, and `mi_writer`.
Integration role is to keep snapshot output handling centralized rather than duplicating validation/serialization rules. Study note: API surface is small and intentionally utility-oriented.
