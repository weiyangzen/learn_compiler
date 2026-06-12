# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/Cargo.toml

## Purpose

Defines the `proc-macro-srv` library crate that loads proc-macro dylibs and executes macros for rust-analyzer.

## Important APIs and Data Structures

Important manifest entries include package metadata, `[lib] doctest = false`, dependencies on object/dylib/token infrastructure, Unix-only `libc`, dev dependencies for tests, and feature flags `sysroot-abi` and `in-rust-tree`.

## Control Flow

Cargo builds this crate as a library. The real library code is gated by `sysroot-abi`, while `in-rust-tree` forwards to `sysroot-abi` and enables rustc-private imports.

## Dependencies

Depends on workspace crates `paths`, `span`, `intern`, `ra-ap-rustc_lexer`, `object`, `libloading`, `memmap2`, and `temp-dir`. Tests depend on `expect-test`, `line-index`, and the local `proc-macro-test` fixture.

## Integration Points

This crate is the execution engine consumed by `proc-macro-srv-cli`; its public API is imported by the CLI main loop to list macros, expand macros, and bridge spans.

## Risks

The feature gate is critical: without `sysroot-abi`, the source code in `src/lib.rs` is not active. ABI-sensitive dependencies and rustc-private feature use must match the compiler used to build target proc-macro dylibs.

## Test and Build Signals

Build signals include `cargo check -p proc-macro-srv --features sysroot-abi`, `cargo test -p proc-macro-srv --features sysroot-abi`, and Unix/Windows platform coverage for dynamic loading behavior.
