# Research: sources/perfetto/src/protovm/rw_proto_cursor.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/rw_proto_cursor.h`
- Purpose: public mutable cursor API over `RwProto`.
- Key symbols: `MergeFlags` (`kSkipSubmessages`, `kDelIfSrcEmpty`), nested repeated iterator, and documented `EnterRepeatedFieldByKey` semantics treating repeated messages as key-value collections.
- Dependencies/integration: depends on allocator, node model, and ProtoVM error layer.
- Risks/study notes: `ParentLink` stores structural context for delete and root detection; API comments highlight schema-agnostic behavior but internal correctness still depends on wire-type compatibility.
