# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/lib.miri.rs

## Purpose
Provides a minimal crate root used for Miri integration, re-exporting the real compiler-builtins crate.

## Important APIs/Data Structures
The file is `#![no_std]`, enables `rustc_private`, imports `compiler_builtins` as `real`, and `pub use real::*`.

## Control Flow
There is no runtime control flow. It is a compile-time facade around the real crate.

## Dependencies
Depends on the `compiler_builtins` crate being available under the extern name and on Miri/rustc-private build context.

## Integration Points
Allows Miri to use compiler-builtins definitions without duplicating module contents.

## Risks
Any mismatch between this facade and the real crate features can hide or expose different APIs under Miri. `rustc_private` ties it to compiler internals.

## Test/Build Signals
Miri-oriented builds should compile this crate root and resolve `pub use real::*`. There are no direct runtime tests beyond consumers being able to link expected builtins.
