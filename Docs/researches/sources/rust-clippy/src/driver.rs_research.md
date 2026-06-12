# Research: sources/rust-clippy/src/driver.rs

## Purpose
Implementation of the `clippy-driver` binary, wrapping rustc while injecting Clippy lint registration, configuration tracking, version reporting, and rustc-compatible argument behavior.

## Important APIs/Data Structures
Important pieces include `arg_value`, `has_arg`, `track_clippy_args`, `track_files`, callback structs for rustc and Clippy modes, `display_help`, `help_message`, and `main`. `ClippyCallbacks` mutates rustc interface config to register Clippy lints and passes.

## Control Flow
Startup initializes rustc diagnostics and ICE hooks, parses raw arguments, supports `--rustc`, `--version`, `--help`, sysroot forwarding, and Clippy argument injection. In Clippy mode it reads config, registers lint groups/passes, tracks dependency inputs, disables selected MIR/format optimizations, then delegates to rustc driver execution.

## Dependencies
Depends on rustc private crates (`rustc_driver`, `rustc_interface`, `rustc_session`, `rustc_span`), `clippy_config`, `clippy_lints`, `clippy_utils::sym`, `declare_clippy_lint`, and `rustc_tools_util`.

## Integration Points
This is the bridge between Cargo/rustc invocation and Clippy lint execution. `cargo-clippy` points `RUSTC_WORKSPACE_WRAPPER` here, while lint registration and config file tracking connect the driver to the lint crates and Cargo rebuild behavior.

## Risks
Argument compatibility and rustc internal API drift are the major risks. Incorrect dep tracking can leave stale lint results, and MIR/format option changes can alter lint behavior. The use of rustc private APIs means toolchain pinning is important.

## Test/Build Signals
Unit tests cover argument helpers. Integration, dogfood, compile-test, and UI harnesses provide broader signals because most Clippy runs pass through this driver.
