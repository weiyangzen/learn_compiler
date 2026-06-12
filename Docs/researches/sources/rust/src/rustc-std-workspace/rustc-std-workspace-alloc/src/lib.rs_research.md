# Research: sources/rust/src/rustc-std-workspace/rustc-std-workspace-alloc/src/lib.rs

## Purpose
This crate is a `no_std` shim that reexports the real `alloc` crate under the workspace crate name `rustc-std-workspace-alloc`.

## Important APIs/Data Structures
The public API is `pub use the_alloc::*;`, after `extern crate alloc as the_alloc;`. It exposes the full `alloc` surface.

## Control Flow
There is no runtime control flow. Compilation imports `alloc` and publicly reexports all of it.

## Dependencies
It depends on the built-in `alloc` crate and uses `#![no_std]`.

## Integration Points
Crates in the Rust standard library workspace can depend on this shim to access allocation APIs while fitting workspace dependency constraints.

## Risks
The shim deliberately exposes everything from `alloc`; any compatibility behavior is inherited from `alloc`. Removing `no_std` or changing the reexport would break downstream crates.

## Test/Build Signals
Successful compilation is the primary signal. There are no local tests.
