# Research: sources/perfetto/src/proto_utils/pb_to_txt.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/proto_utils/pb_to_txt.cc`
Descriptor-driven binary-proto to textproto conversion. `PbToTxt()` constructs a `trace_processor::DescriptorPool`, loads a serialized `FileDescriptorSet`, then uses `protozero_to_text::ProtozeroToText` with newline formatting. Exposed entrypoints are `TraceConfigPbToTxt` and `TraceSummarySpecPbToTxt`, each bound to a specific embedded descriptor blob and fully-qualified message name. Integration role is shared utility logic for CLI, tests, and WASM.
