# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/stream_writer_abi.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/stream_writer_abi.h`
Low-level protozero stream-writer ABI. `PerfettoStreamWriter` exposes raw chunk pointers and counters, while functions manage chunk rollover, slow-path appends, reserved bytes, and patch annotations for deferred size backfilling. This is binary-tooling-critical because many higher-level Rust protobuf helpers sit directly on this writer contract.
