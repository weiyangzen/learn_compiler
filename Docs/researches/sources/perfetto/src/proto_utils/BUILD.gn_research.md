# Research: sources/perfetto/src/proto_utils/BUILD.gn

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/proto_utils/BUILD.gn`
Defines the proto conversion utilities: `txt_to_pb`, `pb_to_txt`, CLI `main`, optional WASM target, generated descriptor blobs, and unit tests. Dependencies reveal the implementation is descriptor-driven and shared across native CLI and UI/WASM use. `enable_perfetto_ui` gates the web build. Integration-wise this is tooling rather than trace collection runtime.
