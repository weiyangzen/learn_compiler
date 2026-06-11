# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/stream_writer.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/stream_writer.rs`
`StreamWriter` wraps `PerfettoStreamWriter` and provides append/reserve operations plus written-size accounting. It is the byte-oriented foundation under `PbMsg`, `HeapBuffer`, and packet emission, and it relies on Perfetto slowpath FFI calls to grow chunks. There is one visible implementation risk worth flagging: `append_byte()` holds a mutable `RefCell` borrow and then calls `available_bytes()`, which also mutably borrows the same `RefCell`, so this path appears prone to runtime borrow panics if exercised.
