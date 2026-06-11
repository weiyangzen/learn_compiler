# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/tracing_session_abi.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/tracing_session_abi.h`
C ABI for controlling trace sessions. It provides creation for system/in-process sessions, setup, async/blocking start/stop/flush, callback registration, trace reading, and destruction. Integration role is driving capture lifecycle from Rust examples; risks are callback threading and the need to respect blocking vs async semantics.
