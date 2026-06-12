# Research: sources/rust/compiler/rustc_public/src/error.rs

## Purpose
This module centralizes generic `rustc_public` error handling and compiler-run result errors.

## Important APIs/data structures
The `error!` macro builds `Error` values with formatted strings. `CompilerError<T>` distinguishes `Failed`, `Interrupted(T)`, and `Skipped` compiler runs. `Error` is a simple string-backed API error and implements the bridge `Error` trait, `Display`, `Debug`, `std::error::Error`, `From<&str>`, and `From<io::Error>`.

## Control flow
Bridge code constructs `Error` through `bridge::Error::new` or `from_internal`. Driver macros convert compiler outcomes into `CompilerError`. Display and Debug implementations format user-facing status messages.

## Dependencies
The module depends on standard formatting and IO types plus `rustc_public_bridge::bridge`.

## Integration points
All fallible public APIs use `Error`, including allocation, MIR type derivation, instance resolution, ABI queries, layout queries, and driver execution. `CompilerError` is returned by `run!` and `run_with_tcx!`.

## Risks
String-backed errors lose structured context. `CompilerError::Failed` intentionally groups normal compiler errors and fatal errors, which limits downstream discrimination. `from_internal` uses debug formatting and may expose unstable internal representations.

## Test/build signals
Unit tests should cover Display/Debug text, IO conversion, bridge error construction, and driver macro result mapping for skipped, interrupted, and failed compilations.
