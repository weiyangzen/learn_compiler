# Research: sources/rust/src/rustc-std-workspace/rustc-std-workspace-core/src/lib.rs

## Purpose
This crate is a `no_std` shim that reexports Rust's `core` crate.

## Important APIs/Data Structures
The implementation imports `core` as `the_core` and publicly reexports everything with `pub use the_core::*;`.

## Control Flow
There is no runtime control flow. The file only declares crate attributes, an extern crate alias, and a public glob reexport.

## Dependencies
It depends on the compiler-provided `core` crate and uses `#![no_std]`.

## Integration Points
The crate is used by standard-library workspace packages that need a Cargo dependency representing `core`.

## Risks
The public surface exactly follows `core`. Any non-glob or filtered reexport would change downstream expectations.

## Test/Build Signals
Successful compilation is the signal. The file contains no unit tests.
