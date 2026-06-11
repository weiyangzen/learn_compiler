# Research: sources/perfetto/src/ipc/BUILD.gn

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/ipc/BUILD.gn`
- Purpose: build graph for Perfetto’s internal IPC layer, split into `client`, `host`, `common`, fuzzers, tests, proto generation, and a merged `perfetto_ipc` component target.
- Important symbols/config: hard `assert(enable_perfetto_ipc)`; visibility differs for static-library vs component builds; `perfetto_proto_library("test_messages_@TYPE@")` generates test protos for `ipc`, `zero`, and `cpp`.
- Dependencies/integration: core deps are `../base`, `../base:unix_socket`, generated wire-protocol protos, and public include targets.
- Risks/study notes: Bazel-specific `perfetto_ipc` fusion exists because Bazel lacks a GN `source_set` equivalent. This file is the authoritative layering definition for IPC client/host/common separation.
