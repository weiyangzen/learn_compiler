# Research: sources/rust/library/std/src/os/rtems/mod.rs

## Purpose
Defines the RTEMS-specific `std::os::rtems` module surface. It enables raw type support and exposes filesystem extensions.

## Important APIs/Data Structures
The module exports `pub mod fs` and an internal `pub(crate) mod raw`. It carries `#![stable(feature = "raw_ext", since = "1.1.0")]` and forbids unsafe operations inside unsafe functions.

## Control Flow
There is no runtime control flow. The file is a compile-time module declaration layer.

## Dependencies
Depends on sibling files `fs.rs` and `raw.rs`. It is itself included by the platform `std::os` module selection for RTEMS.

## Integration Points
External users consume `std::os::rtems::fs`. Raw aliases remain crate-visible through `pub(crate) mod raw`, supporting implementation compatibility without making the module public from this file.

## Risks
Because this is a module boundary, accidental visibility changes would affect the public RTEMS API. The `unsafe_op_in_unsafe_fn` lint protects future unsafe additions but has no current body to check.

## Test/Build Signals
Signals are compile-time: module resolution must find `fs.rs` and `raw.rs`, and rustdoc stability attributes must match the platform API policy. No direct tests are defined here.
