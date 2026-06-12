# Research: sources/rust/library/portable-simd/crates/core_simd/src/simd/prelude.rs

## Purpose
This file defines the portable SIMD prelude, a glob-import convenience module for common SIMD types, aliases, traits, and macros.

## Important APIs/Data Structures
It re-exports `Mask`, `Select`, `Simd`, `ToBytes`, comparison traits, numeric traits, pointer traits, `simd_swizzle`, vector aliases for all supported primitive types, and mask aliases for supported mask widths.

## Control Flow
There is no runtime control flow. The file is a curated list of `pub use` statements, with `#[doc(no_inline)]` and `#[rustfmt::skip]` to preserve documentation and readable grouped exports.

## Dependencies
It depends on the parent `simd` module exports and submodules `cmp`, `num`, and `ptr`.

## Integration Points
Examples import `core_simd::simd::prelude::*`, making this file the ergonomic integration layer for most user code.

## Risks
Omitting a core trait can make methods unavailable after prelude import. Exporting too much could expose unstable or internal names. Alias lists must stay synchronized with `alias.rs`.

## Test/Build Signals
Examples using only the prelude for aliases and methods validate this file. Rustdoc output also confirms the prelude's public shape.
