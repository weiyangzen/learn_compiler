# Research: sources/rust/compiler/rustc_log/Cargo.toml

## Purpose

This manifest defines the small `rustc_log` crate that lets tools initialize rustc-compatible tracing without depending on the full driver crate.

## Important APIs and Data Structures

- Package metadata: `name = "rustc_log"`, `version = "0.0.0"`, and `edition = "2024"`.
- Dependencies: `tracing`, `tracing-core`, `tracing-subscriber` with selected formatting/filtering features, and `tracing-tree`.
- Feature `max_level_info` forwards to `tracing/max_level_info` and `tracing/release_max_level_info`.

## Control Flow

Cargo resolves this manifest before compiling `src/lib.rs`. The selected dependencies determine which subscriber formats and filters are available, including JSON, ANSI color, env-filter, `smallvec`, and `parking_lot` support.

## Dependencies

The crate is intentionally limited to tracing-related dependencies. `tracing-subscriber` has default features disabled and explicitly enables only the features rustc logging needs.

## Integration Points

Compiler crates and external rustc debugging tools can depend on `rustc_log` directly. The `max_level_info` feature coordinates compile-time tracing level limits with downstream tools.

## Risks

Changing tracing versions or feature sets can break tools that rely on rustc's logging behavior or increase dependency weight. Removing `json` or `env-filter` support would break environment-controlled logger modes implemented in `src/lib.rs`.

## Test and Build Signals

Signals include `cargo check` of `rustc_log`, successful compilation with and without `max_level_info`, and runtime smoke tests that initialize default, tree, and JSON logging modes from environment-like configuration.
