# Research: sources/perfetto/src/tools/proto_merger/proto_file_serializer.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/proto_merger/proto_file_serializer.cc`
- Serializes `ProtoFile` back into parseable `.proto` text, including preserved comments, options, and “deleted upstream” sections.
- Important symbols: `DeletedComment`, `SerializeComments`, `SerializeOptions`, `SerializeEnum`, `SerializeField`, `SerializeMessage`, `ProtoFileToDotProto`.
- Dependencies: `ProtoFile` model plus Perfetto string utils.
- Integration role: final output stage of `proto_merger`; it turns merged state back into source text users can check in.
- Risks/study notes: serializer preserves only constructs represented in `ProtoFile`; deleted items are emitted as live proto declarations preceded by comments, so downstream consumers must understand that “deleted” is documentary, not syntactic removal.
