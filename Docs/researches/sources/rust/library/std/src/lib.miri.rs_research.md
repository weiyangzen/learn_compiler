# Research: sources/rust/library/std/src/lib.miri.rs

## Purpose
This file is a tiny Miri-specific replacement crate root. Its comment points readers to bootstrap logic named `MIRI_REPLACE_LIBRS_IF_NOT_TEST`, and it re-exports the real standard library when Miri needs this shim.

## Important APIs and Data Structures
- `#![no_std]` prevents this shim from linking to the standard library as its own implicit dependency.
- `extern crate std as realstd;` imports the actual standard library under a different crate name.
- `pub use realstd::*;` re-exports the real standard library surface.

## Control Flow
There is no runtime control flow. The file participates only in crate setup: it aliases `std` as `realstd` and makes all of `realstd` publicly visible from the shim crate.

## Dependencies
The file depends on bootstrap/Miri build configuration selecting it in place of the normal `lib.rs` when appropriate. It depends directly on an externally provided `std` crate and on compiler support for `#![no_std]`.

## Integration Points
The integration point is Rust's bootstrap and Miri test setup, not normal `std` compilation. By re-exporting `realstd`, code compiled against this crate can continue using the normal `std` API surface while Miri controls crate replacement behavior.

## Risks
- If bootstrap replacement conditions change, this shim could accidentally be used or omitted in the wrong mode.
- Because it re-exports all of `realstd`, any mismatch in crate identity or lang item expectations could surface as confusing compile-time errors.
- The file intentionally contains no local API definitions; adding any could diverge from the real standard library.

## Test/Build Signals
Validation comes from Miri/bootstrap builds that select this file. A successful signal is that Miri-targeted standard-library tests compile while resolving `std` items through the re-exported `realstd`.
