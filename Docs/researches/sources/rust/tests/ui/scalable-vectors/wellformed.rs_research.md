# Research: sources/rust/tests/ui/scalable-vectors/wellformed.rs
## Purpose
This listed file exercises scalable SIMD vector type checking and codegen restrictions for `wellformed`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- struct `ScalableU8`
- struct `ScalableU16`
- struct `ScalableU32`
- struct `ScalableU64`
- struct `ScalableU128`
- struct `ScalableI8`
- struct `ScalableI16`
- struct `ScalableI32`
- struct `ScalableI64`
- struct `ScalableI128`
- struct `ScalableF16`
- struct `ScalableF32`
- struct `ScalableF64`
- struct `ScalableBool`
- struct `ScalableTuple`
- Attributes present: `#![feature(rustc_attrs)]`, `#[rustc_scalable_vector(16)]`, `#[rustc_scalable_vector(8)]`, `#[rustc_scalable_vector(4)]`, `#[rustc_scalable_vector(2)]`, `#[rustc_scalable_vector(1)]`, `#[rustc_scalable_vector]`.

## Control Flow
- The file is mostly declarative: rustc parses the listed items, resolves names/types, and compares diagnostics against annotations.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: --crate-type=lib`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Scalable vector validation is tied to target architecture support and LLVM scalable-vector restrictions.

## Test/Build Signals
- Compiletest directives observed: `check-pass`, `compile-flags: --crate-type=lib`, `only-aarch64`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(rustc_attrs)]`, `#[rustc_scalable_vector(16)]`, `#[rustc_scalable_vector(8)]`, `#[rustc_scalable_vector(4)]`, `#[rustc_scalable_vector(2)]`, `#[rustc_scalable_vector(1)]`, `#[rustc_scalable_vector]`.
- Platform/configuration tokens seen in source: `aarch64`.
- Source size: 49 line(s), 938 byte(s), from the listed file only.
