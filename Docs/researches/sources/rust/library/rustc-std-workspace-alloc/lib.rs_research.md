# Research: sources/rust/library/rustc-std-workspace-alloc/lib.rs

## Purpose
This shim re-exports the standard-library `alloc` crate for compiler workspace consumers.

## Important APIs/Data Structures
The file uses `#![no_core]` and imports `extern crate alloc as foo` to avoid name conflicts, then `pub use foo::*` to forward the full public surface.

## Control Flow
There is no runtime logic. Compilation resolves the renamed extern crate and creates a pure re-export facade.

## Dependencies
It depends on the `alloc` crate supplied by the manifest path dependency and on compiler support for `no_core`.

## Integration Points
This crate participates in rustc's standard-library workspace graph. Downstream crates can refer to `rustc-std-workspace-alloc` while effectively using `alloc` APIs.

## Risks
The rename is essential because `alloc` also contains an `alloc` module. Removing it can create namespace conflicts. Adding logic would undermine the shim's purpose.

## Test/Build Signals
Successful compilation confirms the shim resolves. No tests, benches, or docs are configured.
