# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/common/gen_rust.rs

## Purpose

`common/gen_rust.rs` writes the generated Rust workspace, test crates, FFI bindings, test loops, and build scripts for intrinsic comparisons.

## Important APIs/Data Structures

Important APIs are `write_bin_cargo_toml`, `write_lib_cargo_toml`, `write_lib_rs`, `write_bindings_rust`, and `write_build_rs`; important helpers are `generate_rust_test_loop`, `create_rust_test`, `PASSES`, `COMMON_RUST_DEFINITIONS`, and `concatln!`.

## Control Flow

`write_lib_rs` emits crate attributes, platform cfg/import text, NaN-aware equality wrappers, static value arrays, FFI bindings, and one Rust test per intrinsic. Each test enumerates immediate specializations, loads deterministic arguments for `PASSES` iterations, calls both Rust and C wrapper implementations, and asserts equal results with special handling for floats and SIMD vectors.

## Dependencies

Dependencies are `ArgumentList`, `Intrinsic`, `IntrinsicTypeDefinition`, `TypeKind`, `Indentation`, `itertools`, environment package metadata, and the generated C files compiled through `cc`.

## Integration Points

This module is the Rust half of the intrinsic-test output and is invoked by `SupportedArchitectureTest::generate_rust_file` for each chunk.

## Risks

Risks include generated unsafe FFI signatures, NaN equality transmute assumptions, feature-gate requirements (`simd_ffi`, `f16`), combinatorial immediate specializations, and architecture compiler flags drifting from supported intrinsics.

## Test/Build Signals

Build/test signals are generated `rust_programs` workspaces compiling, C wrapper link success, and generated unit tests comparing Rust and C intrinsic results over deterministic input arrays.
