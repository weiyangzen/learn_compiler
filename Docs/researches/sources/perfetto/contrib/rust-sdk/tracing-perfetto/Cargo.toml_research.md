# Research: sources/perfetto/contrib/rust-sdk/tracing-perfetto/Cargo.toml

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/contrib/rust-sdk/tracing-perfetto/Cargo.toml`
Defines `tracing-perfetto-sdk` as a Rust 2024 crate layering `tracing-subscriber` onto `perfetto-sdk`, with an example target `examples/tracing.rs`. Feature wiring is minimal: `default = ["vendored"]`, `vendored` passes through to `perfetto-sdk`, and `intrinsics` enables the SDK intrinsics path. Integration role is packaging rather than logic; the main study point is that this crate deliberately keeps `default-features = false` on `tracing*` and Perfetto dependencies, so behavior is feature-gated and footprint-conscious.
