# Research: sources/rust/src/tools/generate-windows-sys/Cargo.toml

## Purpose

Declares the `generate-windows-sys` tool used to regenerate Windows syscall/binding support for Rust's standard library.

## Important APIs/Data Structures

The manifest sets edition 2021 and depends on `windows-bindgen` 0.66.0.

## Control Flow

Cargo builds `src/main.rs`, which sorts a bindings specification and invokes `windows_bindgen::bindgen`.

## Dependencies

Depends on the `windows-bindgen` crate and the standard library source tree layout.

## Integration Points

Used by Rust maintainers to refresh `library/std/src/sys/pal/windows/c/windows_sys.rs`.

## Risks

A `windows-bindgen` upgrade or bindings.txt format change can alter generated output substantially.

## Test/Build Signals

Build signals are successful compilation and successful invocation against a Rust repository checkout.
