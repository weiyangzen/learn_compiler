# Research: sources/perfetto/src/trace_processor/util/proto_profiler.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/proto_profiler.h`
Purpose: declares the size-profiler API and the stable path representation returned alongside each sample. Important symbols are `SizeProfileComputer::Field`, `FieldPath`, `Reset`, `GetNext`, `GetPath`, and internal `State`; hashing support allows field paths to be used as map keys. Integration role: consumer code can repeatedly sample protobuf structures without compile-time knowledge of the message type. Study note: `Field` equality/hash ignore human-readable `field_name_`, using numeric field id and type name as identity.
