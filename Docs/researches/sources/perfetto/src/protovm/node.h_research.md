# Research: sources/perfetto/src/protovm/node.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/node.h`
- Purpose: defines the schema-agnostic in-memory tree used by `RwProto`.
- Key symbols: `Node` variant alternatives (`Bytes`, `Empty`, `IndexedRepeatedField`, `MappedRepeatedField`, `Message`, `Scalar`); `MapNode` + `IntrusiveMap` model keyed ownership via intrusive trees; `has_been_merged` tracks merge semantics.
- Dependencies/integration: built on `OwnedPtr`, `Scalar`, and `base::IntrusiveTree`; forms the storage contract for allocator/cursor/serializer code.
- Risks/study notes: repeated fields are modeled as structural nodes keyed either by index or by logical map key, not both simultaneously; `Bytes` stores untyped payload plus size, so schema meaning is deferred to traversal logic.
