# Research: sources/perfetto/src/protovm/rw_proto_cursor.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/rw_proto_cursor.cc`
- Purpose: mutable cursor implementation for editing the `RwProto` node tree.
- Key symbols: navigation (`HasField`, `EnterField`, `EnterRepeatedFieldAt`, `IterateRepeatedField`, `EnterRepeatedFieldByKey`), mutations (`SetBytes`, `SetScalar`, `Merge`, `Delete`), and many conversion helpers (`ConvertToMessageIfNeeded`, `ConvertToIndexedRepeatedFieldIfNeeded`, `ConvertToMappedRepeatedFieldIfNeeded`).
- Dependencies/integration: uses allocator-backed node creation/deletion, intrusive maps, `protozero::ProtoDecoder`, and ProtoVM status macros; this is the core state-manipulation engine behind executor ops.
- Risks/study notes: many operations repurpose node types in place, so access pattern matters; indexed and mapped repeated-field views are mutually exclusive; merge semantics are nuanced: repeated fields replace prior contents, `kSkipSubmessages` preserves already-materialized submessages, `kDelIfSrcEmpty` deletes empty length-delimited fields, and mapped repeated-field merge is explicitly unsupported.
