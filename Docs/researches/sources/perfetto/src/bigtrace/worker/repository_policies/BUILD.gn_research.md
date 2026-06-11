# Research: sources/perfetto/src/bigtrace/worker/repository_policies/BUILD.gn

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/worker/repository_policies/BUILD.gn`
- Purpose: GN source set for trace-loading policy implementations.
- Important symbols/config: target `repository_policies` includes GCS, local filesystem, and abstract loader interface files; assert requires grpc and trace processor support.
- Dependencies/integration: links HTTP client, gRPC, trace processor core/RPC/JSON utilities, and `src/base`.
- Risks/study notes: this is the extension point for adding more repositories/object stores.
