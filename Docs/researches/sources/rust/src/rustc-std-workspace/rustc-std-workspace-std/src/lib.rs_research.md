# Research: sources/rust/src/rustc-std-workspace/rustc-std-workspace-std/src/lib.rs

## Purpose
This library reexports the full Rust `std` crate under the `rustc-std-workspace-std` crate name.

## Important APIs/Data Structures
The entire public API is `pub use std::*;`.

## Control Flow
There is no runtime control flow. The file is a pure public reexport.

## Dependencies
It depends on the compiler-provided `std` crate.

## Integration Points
Standard-library workspace crates can depend on this shim when they need a Cargo crate name for `std`.

## Risks
The shim must stay transparent. Adding wrapper APIs or filtering exports would alter downstream behavior.

## Test/Build Signals
Successful compilation is the only local signal; no tests are defined.
