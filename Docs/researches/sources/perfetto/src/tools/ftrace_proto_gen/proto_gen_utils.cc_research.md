# Research: sources/perfetto/src/tools/ftrace_proto_gen/proto_gen_utils.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/ftrace_proto_gen/proto_gen_utils.cc`
Purpose: lower-level utilities for verification-output streams, event-name parsing, camel-case conversion, type inference/merging, and in-memory proto model manipulation. Important symbols are `VerifyStream`, `FtraceEventName`, `ProtoType`, `InferProtoType`, `GetCommon`, and `Proto::UnionFields/ToString`; integration role is shared mechanics used by the generator and tests; risks/study notes: `VerifyStream` formats `cc/proto` files via bundled `clang-format` in its destructor, and `InferProtoType` is intentionally heuristic/widening rather than schema-perfect.
