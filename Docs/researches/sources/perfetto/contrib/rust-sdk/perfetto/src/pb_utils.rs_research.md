# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/pb_utils.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/pb_utils.rs`
This file provides low-level protobuf wire helpers: `PbWireType`, tag construction, varint/fixed encoders, varint parsing, ZigZag helpers, packed-varint parsing, and float/double bit-casts. These functions underpin `pb_msg.rs` and the generated message macros, so they are the ABI-sensitive core of serialization. Risks are mostly caller-side: buffer sizes are unchecked for writes, `pb_parse_varint` returns `(0, 0)` on malformed/truncated input, and `pb_parse_packed_varints` silently stops at the first bad element.
