# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/pb_decoder.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/pb_decoder.rs`
`PbDecoder` wraps Perfetto’s protobuf decoder as an iterator over `(field_number, PbDecoderField)` tuples, exposing varint/fixed/delimited/fixed32 wire forms. It depends on `pb_utils::PbWireType` and `PerfettoPbDecoderParseField`, and is used in tests to validate bytes emitted by the encoder and tracing session plumbing. The main risk is error visibility: any non-OK decoder status currently terminates iteration silently, so malformed/truncated messages are not distinguished from clean EOF except for invalid wire types.
