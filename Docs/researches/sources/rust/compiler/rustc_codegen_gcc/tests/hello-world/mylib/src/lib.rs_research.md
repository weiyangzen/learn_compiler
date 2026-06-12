# Research: sources/rust/compiler/rustc_codegen_gcc/tests/hello-world/mylib/src/lib.rs

## Purpose

`lib.rs` defines the tiny library API used by the hello-world Cargo smoke test. Its purpose is to ensure a path dependency is compiled and linked through rustc_codegen_gcc.

## Important APIs/Data Structures

The important API is `pub fn my_func(a: i32, b: i32) -> i32`, a simple arithmetic function exported to the dependent binary crate.

## Control Flow

Cargo compiles this library first, then the parent executable imports and calls `my_func`. The function body performs integer arithmetic without unsafe code or external dependencies.

## Dependencies

Dependencies are only the Rust standard prelude and Cargo package metadata. The backend-specific dependency is external selection of rustc_codegen_gcc.

## Integration Points

This file integrates with `hello-world/src/main.rs` as a path dependency, covering cross-crate symbol generation and linking in a minimal setting.

## Risks

Risks are intentionally low; useful failures would indicate basic crate dependency, arithmetic lowering, or linking problems.

## Test/Build Signals

Signals are successful `cargo run` under the GCC backend and the executable observing the expected result from `my_func`.
