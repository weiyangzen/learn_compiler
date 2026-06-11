# Research: sources/perfetto/src/proto_utils/txt_to_pb.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/proto_utils/txt_to_pb.cc`
Descriptor-driven textproto parsing for `TraceConfig` and `TraceSummarySpec`. It delegates to `protozero::TextToProto` with embedded descriptor blobs and fixed root message names, returning `StatusOr<std::vector<uint8_t>>`. Purpose is the inverse of `pb_to_txt.cc`. Integration role is shared by CLI, tests, and WASM bindings.
