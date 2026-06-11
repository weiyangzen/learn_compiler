# Research: sources/perfetto/src/tools/proto_merger/proto_merger.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/proto_merger/proto_merger.h`
- Public API for merging two `ProtoFile` instances with an `Allowlist`.
- Important symbols: `MergeProtoFiles` and the comments summarizing merge policy.
- Dependencies: Perfetto `Status`, local `allowlist.h`, `proto_file.h`.
- Integration role: exposes the core merger to the CLI and any tests/other tooling.
- Risks/study notes: documented behavior explicitly says field option changes from upstream are ignored and type changes require manual intervention.
