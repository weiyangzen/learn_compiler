# Research: sources/rust/library/windows-sys/src/lib.rs

## Purpose
This file makes the local `windows-sys` shim non-compilable by emitting a compile-time error. It is a guardrail confirming that the replacement crate is used only for dependency resolution and vendoring size reduction.

## Important APIs/Data Structures
There are no APIs or data structures. The entire file is `compile_error!("This crate should never be compiled");`.

## Control Flow
Compilation stops immediately if rustc attempts to build the crate.

## Dependencies
The file has no dependencies beyond Rust's built-in `compile_error!` macro.

## Integration Points
It pairs with `library/windows-sys/Cargo.toml`, which supplies package metadata and placeholder features. Downstream crates may resolve the package, but any actual codegen path must avoid it.

## Risks
The risk is intentional: any true use of `windows-sys` through this shim becomes a hard build failure. That is useful for std's current dependency graph but fragile if future dependencies begin requiring Windows bindings during a std build.

## Test/Build Signals
Passing builds should never compile this file. A failure with this exact compile error is the signal that dependency assumptions changed and the shim is no longer sufficient.
