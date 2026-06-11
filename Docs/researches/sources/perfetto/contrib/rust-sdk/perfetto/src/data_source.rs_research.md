# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/data_source.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/data_source.rs`
This is the main Rust wrapper for Perfetto custom data sources: `DataSource`, `DataSourceArgsBuilder`, `TraceContext`, `Clear`, and RAII `StopGuard`/`FlushGuard` bridge Rust callbacks to `perfetto_sdk_sys`. `register()` serializes a `DataSourceDescriptor`, installs FFI trampolines, configures buffer exhaustion policy, and wires incremental-state create/delete/clear hooks; `trace()` iterates active thread-local instances and emits `TracePacket`s through `PbMsgWriter` and `StreamWriter`. Key integration points are global producer registration, protobuf descriptor generation, and raw callback entrypoints; risks are heavy unsafe/raw-pointer reliance, relaxed atomic layout assumptions, process abort on callback panic, intentionally retained flush callbacks if Perfetto never calls them, raw `on_setup` config bytes with no decode helper, and no visible unregister/destructor path.
