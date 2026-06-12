# Research: sources/rust/compiler/rustc_driver/src/lib.rs

## Purpose

This crate source intentionally contains no driver implementation; it re-exports `rustc_driver_impl` as the public `rustc_driver` API.

## Important APIs/Data Structures

The only API is `pub use rustc_driver_impl::*` with `#[doc(no_inline)]`, preserving the implementation crate's public items without inlining their docs here.

## Control Flow

There is no runtime control flow in this file. Compilation resolves the implementation crate and exposes all of its public symbols from this wrapper crate.

## Dependencies

It depends on the manifest-provided `rustc_driver_impl` crate.

## Integration Points

This wrapper allows code in `rustc_driver_impl` to compile in parallel with other crates while preserving the expected `rustc_driver` crate name for external users and bootstrap wiring.

## Risks

Any public API control must happen in `rustc_driver_impl`; this file exports everything public there. Removing the re-export or changing documentation attributes would affect downstream imports and generated docs.

## Test/Build Signals

Build success confirms `rustc_driver_impl` resolves and re-exports cleanly. API tests should import representative driver items through `rustc_driver`.
