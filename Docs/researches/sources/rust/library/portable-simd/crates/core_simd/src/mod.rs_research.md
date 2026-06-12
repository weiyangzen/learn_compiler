# Research: sources/rust/library/portable-simd/crates/core_simd/src/mod.rs

## Purpose
This file wires the internal portable-simd modules together and defines the public `simd` module exported by the crate root.

## Important APIs/Data Structures
It declares internal modules for swizzling, aliases, casting, formatting, iteration, masks, ops, selection, dynamic swizzles, byte conversion, vector primitives, and vendor support. The public `simd` module includes `core_simd_docs.md`, exposes submodules `prelude`, `num`, `ptr`, and `cmp`, and re-exports aliases, casts, masks, selection, swizzles, `ToBytes`, and vector types.

## Control Flow
There is no runtime control flow. Module declarations and `pub use` statements shape the compile-time namespace.

## Dependencies
It depends on all sibling module files and on `#[macro_use] mod swizzle` so the swizzle macro is available for re-export.

## Integration Points
This is the primary integration point between the crate root and user-facing APIs. Examples import `core_simd::simd::prelude::*` or items from `core_simd::simd`, both of which are defined through this module.

## Risks
Incorrect re-exports can hide public APIs, expose internal APIs, or create rustdoc breakage. Module ordering matters for macro availability and paths used by sibling modules.

## Test/Build Signals
Successful compile of examples, doctests, and docs confirms that public paths such as `core_simd::simd::Simd`, `simd::prelude::*`, `simd_swizzle!`, and numeric traits resolve.
