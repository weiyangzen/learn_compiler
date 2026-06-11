# Research: sources/perfetto/src/bigtrace/worker/BUILD.gn

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/worker/BUILD.gn`
- Purpose: GN target for the Bigtrace worker executable.
- Important symbols/config: gated by trace processor + sqlite + grpc enablement; target `worker_main` includes service implementation and links repository policy loaders.
- Dependencies/integration: depends on `cpp_httplib`, gRPC, trace processor RPC serialization, worker proto targets, and `repository_policies`.
- Risks/study notes: build graph shows workers embed trace loading and trace processing directly rather than delegating to an external service.
