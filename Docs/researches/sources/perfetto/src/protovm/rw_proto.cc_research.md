# Research: sources/perfetto/src/protovm/rw_proto.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/rw_proto.cc`
- Purpose: owns the mutable schema-agnostic proto tree and serializes it back to wire format.
- Key symbols: ctor initializes empty root, dtor asks allocator to recursively release referenced data, `GetRoot` returns cursor, `Serialize` / `SerializeField` emit node tree into `protozero::Message`.
- Dependencies/integration: depends on `Node`, `Allocator`, `RwProtoCursor`, and `protozero::Message`; used as VM incremental state.
- Risks/study notes: serialization preserves intrusive-map iteration order, so repeated-field order depends on index/key ordering in those maps; root may also hold raw bytes and gets appended directly without decomposition.
