# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/heap_buffer.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/heap_buffer.h`
C ABI for a heap-backed protobuf serialization buffer. It exposes create/copy/destroy operations around a caller-owned `PerfettoStreamWriter`. Integration role is easy off-trace packet serialization, used by Rust examples to build config/query protobufs in memory.
