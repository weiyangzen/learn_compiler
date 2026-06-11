# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/tracing_session.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/tracing_session.rs`
`TracingSession` wraps Perfetto session creation, setup, start/stop, flush, and blocking trace reads, with callback trampolines that convert FFI callbacks back into Rust closures. It is the consumer-side runtime counterpart to `Producer` and `DataSource`, and tests use it to prove end-to-end registration, event emission, and trace extraction. Main risks are raw-pointer callback ownership, process abort on panic inside callbacks, possible callback leaks if Perfetto never delivers terminal callbacks, and lossy `Duration` to `u32` timeout casting in `flush_async()`/`flush_blocking()`.
