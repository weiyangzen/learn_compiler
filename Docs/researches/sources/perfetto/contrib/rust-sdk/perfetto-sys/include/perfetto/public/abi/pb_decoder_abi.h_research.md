# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/pb_decoder_abi.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/pb_decoder_abi.h`
C ABI for protobuf field decoding from a contiguous buffer. It defines `PerfettoPbDecoder`, status codes, wire-type-specific field storage, and parse/skip entry points. This is the low-level basis for the Rust `pb_decoder` wrapper and the examples’ manual config/result parsing.
