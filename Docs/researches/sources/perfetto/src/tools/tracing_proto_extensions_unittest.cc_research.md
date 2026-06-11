# Research: sources/perfetto/src/tools/tracing_proto_extensions_unittest.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/tracing_proto_extensions_unittest.cc`
- Unit tests covering JSON parsing, registry validation invariants, and descriptor generation behavior.
- Important coverage: `range` vs `ranges`, missing/unknown fields, gaps/overlaps, unallocated rules, remote-entry handling, wrong scope, and proto-without-extend rejection.
- Dependencies: local API, `TmpDirTree`, test utils, gtest/gmock.
- Integration role: executable specification for the registry format and validation rules.
- Risks/study notes: `GenerateExtensionDescriptorsWithTestProto` depends on repository-relative include behavior (`{"."}, "."`), so it is somewhat environment-sensitive by design.
