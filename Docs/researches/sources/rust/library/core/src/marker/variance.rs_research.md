# Research: sources/rust/library/core/src/marker/variance.rs

## Purpose

This file implements unstable zero-sized marker types for explicitly controlling or documenting variance of type and lifetime parameters. It is re-exported from `core::marker` behind `phantom_variance_markers`.

## Important APIs/Data Structures

- `PhantomCovariant<T>`, `PhantomContravariant<T>`, and `PhantomInvariant<T>` encode type-parameter variance using `PhantomData<fn() -> T>`, `PhantomData<fn(T)>`, and `PhantomData<fn(T) -> T>`.
- `PhantomCovariantLifetime<'a>`, `PhantomContravariantLifetime<'a>`, and `PhantomInvariantLifetime<'a>` wrap the type-level markers around `&'a ()`.
- `Variance` is a sealed marker trait implemented only by these marker types.
- `variance<T: Variance>() -> T` constructs the marker via a sealed associated `VALUE`, equivalent to `Default::default`.
- The private `sealed::Sealed` trait prevents downstream implementations and stores the canonical const value.

## Control Flow

Two macros generate most code. `phantom_type!` creates type-parameter markers plus constructors, sealed impls, `Variance`, `Default`, `Debug`, `Clone`, `Copy`, `TrivialClone`, equality, ordering, and hash impls. `phantom_lifetime!` does the same for lifetime wrappers, mostly through derives. Runtime behavior is trivial: constructors return ZST wrappers, comparisons are always equal, and hash for type markers writes nothing.

## Dependencies

The file depends on `super::PhantomData`, `type_name` for `Debug` output on type markers, `TrivialClone`, `Ordering`, `fmt`, and hash traits. It relies on `#[repr(transparent)]` and `#[rustc_pub_transparent]` for layout guarantees of the public ZST wrappers.

## Integration Points

The module is imported by `marker.rs` and publicly re-exported as part of `core::marker`. Users can place these markers in structs to influence variance without manually writing function-pointer-shaped `PhantomData` fields. The sealed trait integrates with `variance()` so callers can request the marker type by inference.

## Risks

Variance is a compile-time safety property. Changing the inner `PhantomData` shapes would silently alter subtyping behavior for downstream types. Because these are zero-sized layout-guaranteed markers, adding fields or changing repr would violate documented layout expectations. The sealed trait blocks external implementations; exposing it or loosening bounds would make `variance()` construct arbitrary user types.

## Test/Build Signals

Useful signals include compile-fail/pass variance tests, layout tests asserting size zero and alignment one, doctests for `variance()`, and compiler tests for lifetime covariance/contravariance/invariance. Since behavior is mostly type checking, UI tests are more important than runtime tests.
