# Research: sources/rust/library/std/Cargo.toml

## Purpose
This manifest defines the Rust standard library crate, its platform dependencies, feature flags, test targets, and benchmark target.

## Important APIs/Data Structures
The package is `std`, edition 2024, built as both `dylib` and `rlib`. Core dependencies include `core`, `alloc`, `std_detect`, `unwind`, `panic_abort`, optional `panic_unwind`, `hashbrown`, `cfg-if`, and backtrace-related crates. Target sections select platform crates such as `libc`, WASI crates, `windows-link`, `hermit-abi`, `fortanix-sgx-abi`, and allocator/runtime support crates. Feature flags configure backtraces, panic strategy, compiler-builtins behavior, unwind implementation, size optimization, and Windows raw dylib imports.

## Control Flow
Cargo uses this manifest to resolve the target-specific dependency graph before `build.rs` adds cfgs. `autobenches = false` keeps benches explicit, and `[[bench]] stdbenches` points at `benches/lib.rs`.

## Dependencies
Dependencies are a mix of in-tree standard library crates and pinned external crates vendored or resolved by the Rust build. Some dependencies are optional and activated by features such as `backtrace`.

## Integration Points
This file is central to build-std, bootstrap, platform support, std tests (`pipe-subprocess`, `sync`, `thread_local`), and `stdbenches`. Public dependency annotations affect downstream metadata.

## Risks
Target cfg expressions are easy to break and can affect only one platform. Feature changes may alter ABI, panic behavior, backtrace symbolization, or allocator selection. External version bumps can ripple into bootstrap reproducibility.

## Test/Build Signals
Signals include `cargo check/build` for std on each target, bootstrap test suites, explicit `[[test]]` targets, and `stdbenches`. Unexpected cfg lint settings help catch unknown target/feature cfgs.
