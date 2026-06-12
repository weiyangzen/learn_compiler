# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv-cli/src/lib.rs

## Purpose

Provides the minimal library entry point for integration tests and non-binary use of the proc-macro server CLI logic.

## Important APIs and Data Structures

The only exported module is `main_loop`, and it is available only with the `sysroot-abi` feature. The crate also enables rustc-private imports under `in-rust-tree`.

## Control Flow

There is no runtime control flow here. Compilation either exposes `main_loop` for tests and the binary or omits it when sysroot ABI support is disabled.

## Dependencies

Depends on feature flags and, under `in-rust-tree`, `rustc_driver` to satisfy rustc-private linkage expectations.

## Integration Points

This file lets integration tests call `proc_macro_srv_cli::main_loop::run` directly with in-memory channels instead of spawning the binary.

## Risks

Consumers must not assume `main_loop` exists without `sysroot-abi`. Feature mismatches lead to compile errors in tests or unsupported runtime behavior in the binary fallback.

## Test and Build Signals

Covered by compiling the CLI tests with `sysroot-abi`. There is no standalone unit test for this shim.
