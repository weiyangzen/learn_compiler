# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/heap_buffer.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/heap_buffer.rs`
`HeapBuffer` is a small FFI-backed serialization sink that lets `StreamWriter` output land in heap-owned storage and later be copied into a Rust slice. It depends directly on `PerfettoHeapBufferCreate/CopyInto/Destroy` and is used by higher layers when they need a complete encoded protobuf blob, notably descriptor/config building. Integration is simple but important for bootstrapping config bytes; the main risk is caller discipline around destination sizing, since the wrapper does not validate that `dst` matches the actual written size.
