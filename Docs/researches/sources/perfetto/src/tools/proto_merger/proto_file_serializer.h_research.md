# Research: sources/perfetto/src/tools/proto_merger/proto_file_serializer.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/proto_merger/proto_file_serializer.h`
- Header for `.proto` text serialization from `ProtoFile`.
- Important symbols: `ProtoFileToDotProto`.
- Dependencies: `proto_file.h`.
- Integration role: narrow API boundary for the serialization stage.
- Risks/study notes: comments document a field-only example; no guarantees about preserving non-modeled file-level syntax.
