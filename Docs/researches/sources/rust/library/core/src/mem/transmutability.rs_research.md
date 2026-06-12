# Research: sources/rust/library/core/src/mem/transmutability.rs

## Purpose

This unstable file defines the compiler-proven transmutability API: `TransmuteFrom<Src, ASSUME>` and the `Assume` const-parameter options that shift particular proof obligations from the compiler to the programmer.

## Important APIs/Data Structures

- `unsafe trait TransmuteFrom<Src, const ASSUME: Assume = { Assume::NOTHING }>` is a lang item, compiler-implemented on the fly, denied explicit user impls, dyn-incompatible, and coinductive.
- `TransmuteFrom::transmute(src)` provides a default union-based bit reinterpretation through `ManuallyDrop`.
- `Assume` has boolean fields `alignment`, `lifetimes`, `safety`, and `validity`.
- `Assume` constants include `NOTHING`, `ALIGNMENT`, `LIFETIMES`, `SAFETY`, and `VALIDITY`.
- `Assume::and` combines obligations; `Assume::but_not` removes obligations.
- `Add` and `Sub` delegate to `and` and `but_not`.
- `Assume` implements `ConstParamTy_` for use as an ADT const parameter.

## Control Flow

Trait implementation selection is performed by the compiler, not by library code. The default method constructs a `#[repr(C)]` union with `src: ManuallyDrop<Src>` and `dst: ManuallyDrop<Dst>`, writes `src`, reads `dst`, and unwraps it with `ManuallyDrop::into_inner`. `Assume` operations are simple boolean OR and set-minus operations.

## Dependencies

The file depends on `marker::ConstParamTy_` and, inside the default method, `super::ManuallyDrop`. It relies on rustc lang items `transmute_trait` and `transmute_opts`, feature gating, and compiler layout/provenance analysis.

## Integration Points

`mem/mod.rs` re-exports `Assume` and `TransmuteFrom`. Unsafe code can use trait bounds such as `Dst: TransmuteFrom<Src, { Assume::ALIGNMENT }>` to request a compiler proof modulo selected caller obligations. The const-parameter implementation lets assumptions participate in generic const expressions.

## Risks

This API is explicitly not portable or semver-stable across toolchains, targets, compilations, or defining-crate layout changes. Incorrectly assuming `alignment`, `lifetimes`, `safety`, or `validity` can cause UB. The default union transmute is more permissive than `transmute_copy` because it can extend with trailing uninitialized padding, so proof obligations must match union-transmute semantics rather than byte-for-byte copying.

## Test/Build Signals

Signals include rustc UI tests for when `TransmuteFrom` bounds are and are not satisfied, feature-gate tests, const generic tests for `Assume`, examples for each assumption flag, Miri tests for runtime transmute behavior, and cross-target layout tests because implementation availability can vary by target.
