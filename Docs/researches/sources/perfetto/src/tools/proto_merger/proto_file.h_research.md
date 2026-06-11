# Research: sources/perfetto/src/tools/proto_merger/proto_file.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/proto_merger/proto_file.h`
- Declares the simplified in-memory representation of a `.proto` file used by merger and serializer code.
- Important symbols: `ProtoFile`, nested `Option`, `Member`, `Enum`, `Field`, `Oneof`, `Message`, plus `deleted_*` vectors at each level.
- Dependencies: only STL and protobuf `FileDescriptor` include for conversion entrypoint.
- Integration role: shared contract between descriptor import, merge algorithm, and serializer.
- Risks/study notes: model intentionally omits many proto constructs visible in full descriptors; comment says “descriptor clas” typo, but semantics are clear.
