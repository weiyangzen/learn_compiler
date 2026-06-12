# Research: sources/rust-bindgen/bindgen/log_stubs.rs

## Purpose

This file provides no-op logging macros when the `logging` feature is disabled. It lets the rest of the crate call `error!`, `warn!`, `info!`, `debug!`, and `trace!` unconditionally without depending on the external `log` crate at runtime for non-logging builds.

## Important APIs and Data Structures

- `log!` is the base macro. It accepts both `target: ..., level, args...` and `level, args...` forms, consumes the target and level, and type-checks formatting with `format_args!`.
- `error!`, `warn!`, `info!`, `debug!`, and `trace!` forward to `log!` with an empty level string.
- `#![allow(unused)]` suppresses unused warnings because these macros and generated temporary values are intentionally inert.
- Each macro is annotated with `#[clippy::format_args]` so Clippy understands formatting behavior.

## Control Flow

At crate root, `lib.rs` includes this module only under `#[cfg(not(feature = "logging"))]` and marks it `#[macro_use]`. Every logging macro call then expands to code that binds or formats its arguments enough for type checking and side-effect-free consumption, but emits no logs.

## Dependencies

The file has no external module dependencies. It relies on Rust macro expansion, `format_args!`, and conditional inclusion from `lib.rs`.

## Integration Points

The macros shadow the API shape of the `log` crate macros closely enough for crate code to use the same syntax in both logging and non-logging builds, including `target:` variants. This is especially important in parser and codegen modules that log diagnostics and debug traces frequently.

## Risks

- The stubs do not perfectly emulate every possible `log` macro form, so uncommon syntax added elsewhere could compile with `logging` enabled but fail without it.
- Arguments are still passed to `format_args!`, so format strings and referenced values are type-checked even though messages are discarded.
- Because logs are completely silent in non-logging builds, warnings that developers may expect to inspect are unavailable unless the logging feature is enabled or messages are emitted by other means.

## Test and Build Signals

There are no local tests. The key signal is compiling the crate with `logging` disabled, because that forces all logging calls across the project to type-check against these stubs. A complementary signal is compiling with `logging` enabled to ensure the real `log` macros still accept the same call sites.
