# Research: sources/perfetto/src/protovm/rw_proto.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/rw_proto.h`
- Purpose: documents and declares the mutable protobuf representation used by ProtoVM.
- Key symbols: large design comment describes `Message`, `Empty`, `Bytes`, `Scalar`, `IndexedRepeatedField`, `MappedRepeatedField` roles and memory-management goals.
- Dependencies/integration: exposes only `Cursor`, construction with external `Allocator`, and serialization.
- Risks/study notes: repeated fields and keyed repeated fields are explicit structural node types, which explains later cursor conversion costs and incompatibilities.
