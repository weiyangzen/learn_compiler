# Research: sources/rust/src/tools/miri/src/bin/log/mod.rs

## Purpose

This module is the logging namespace for the Miri binary. It exposes logger setup and keeps the Chrome tracing implementation private to the binary logging subsystem.

## Important APIs/Data Structures

- `pub mod setup` exports logger initialization and deinitialization helpers.
- `mod tracing_chrome` provides an internal tracing layer when the `tracing` feature is enabled.

## Control Flow

There is no runtime logic in this file beyond module inclusion. Rust's module system loads `setup.rs` publicly and `tracing_chrome.rs` privately.

## Dependencies

The module depends on sibling files `setup.rs` and `tracing_chrome.rs`. The latter is itself cfg-gated internally on the `tracing` feature.

## Integration Points

`src/bin/miri.rs` imports `log::setup::{init_early_loggers, init_late_loggers, deinit_loggers}`. `setup.rs` refers to `super::tracing_chrome` when tracing is requested.

## Risks

Making `tracing_chrome` public would expose a vendored implementation that is intended to remain an internal detail. Removing the module would break `MIRI_TRACING` support.

## Test/Build Signals

Build signals are successful compilation of the Miri binary with and without the `tracing` feature. Runtime signals are logger setup under `RUSTC_LOG`, `MIRI_LOG`, and `MIRI_TRACING`.
