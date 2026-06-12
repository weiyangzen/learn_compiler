# Research: sources/rust/compiler/rustc_driver_impl/Cargo.toml

## Purpose

This manifest defines the implementation crate for the Rust compiler driver, including dependencies needed for parsing, sessions, diagnostics, codegen, metadata, pretty-printing, logging, and platform signal handling.

## Important APIs/Data Structures

The package is `rustc_driver_impl`, edition `2024`. It declares feature flags such as `check_only`, `llvm`, `llvm_enzyme`, `llvm_offload`, `max_level_info`, and `rustc_randomized_layouts`. Target-specific dependencies include `libc` for supported Unix signal handling, `windows` for debugger breaks, and `ctrlc` for non-wasm Ctrl-C handling.

## Control Flow

Cargo resolves a broad set of sibling `rustc_*` crates plus external crates like `anstyle`, `jiff`, `serde_json`, `shlex`, and `tracing`. Feature flags forward capabilities into `rustc_interface`, `rustc_log`, `rustc_index`, and `rustc_middle`.

## Dependencies

The dependency list spans frontend AST/HIR crates, parsing, linting, session/config, target specs, codegen traits, metadata, public API support, diagnostics, logging, and utility crates. Conditional dependencies mirror `cfg` gates in `src/lib.rs` and `src/signal_handler.rs`.

## Integration Points

This manifest is the build hub for the rustc executable's main control flow. Its feature forwarding controls which codegen and logging capabilities are compiled into the driver implementation.

## Risks

Dependency and `cfg` drift can trigger unused-crate-dependency lints or missing platform symbols. Feature names must stay aligned with downstream crates. Because this crate sits at the driver layer, dependency changes can affect bootstrap times and binary composition.

## Test/Build Signals

Signals include successful Cargo resolution across feature combinations, platform-specific builds for Unix, Windows, and wasm-excluded paths, and `-Wunused-crate-dependencies` cleanliness.
