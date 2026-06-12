# Research: sources/rust/library/core/src/marker.rs

## Purpose

This file defines Rust's core marker traits and marker types: `Send`, `Sync`, `Sized`, `MetaSized`, `PointeeSized`, `Unsize`, `Copy`, `Unpin`, `PhantomData`, `PhantomPinned`, structural-match and const-parameter markers, function-pointer markers, coercion validation hooks, and reborrow traits. Most items are language items or compiler-known auto traits, so the module is less an ordinary library implementation than a public surface over type-system facts rustc computes.

## Important APIs/Data Structures

- `unsafe auto trait Send` and `unsafe auto trait Sync` model thread-transfer and shared-reference safety; raw pointers have negative impls, and `&T: Send` requires `T: Sync`.
- `Sized`, `MetaSized`, and `PointeeSized` form the unstable sized hierarchy. They are compiler-only traits with `#[lang]`, `#[fundamental]`, coinductive behavior, and denied explicit impls.
- `Unsize<T>` is a compiler-implemented trait for DST coercions, used with `CoerceUnsized`-style pointer containers.
- `StructuralPartialEq` marks const-pattern-safe equality semantics. Primitive, array, slice, and reference impls are generated with `marker_impls!`.
- `Copy` is a `Clone` supertrait with primitive/raw/shared-reference impls and a compiler built-in derive macro.
- `BikeshedGuaranteedNoDrop`, `Destruct`, `Tuple`, `ConstParamTy_`, and `FnPtr` are compiler/language marker traits for union fields, const drop, tuple recognition, const generic parameter types, and function pointer behavior.
- `PhantomData<T>` is a zero-sized ownership/variance/drop-check marker with equality, ordering, hash, copy, clone, default, and structural-match impls.
- `DiscriminantKind` supplies the hidden discriminant type used by `mem::Discriminant`.
- `Freeze`, `UnsafeUnpin`, and `Unpin` are auto traits affecting interior mutability, pin/noalias metadata, and pinning APIs.
- `PhantomPinned` opts types out of `Unpin` and, unstably, `UnsafeUnpin`.
- Built-in macros `Copy`, `ConstParamTy`, and `CoercePointee` expose compiler derives.
- `CoercePointeeValidated`, `Reborrow`, and `CoerceShared` are language hooks for derived pointer coercion validation and reborrow semantics.

## Control Flow

There is little runtime control flow. The main executable logic is trait impl generation through the local `marker_impls!` macro and simple methods on `PhantomData` trait impls. Most behavior is selected by rustc through lang items, auto trait solving, negative impls, derive expansion, and hard-coded trait selection paths referenced in comments. `PhantomData` methods and trait impls always operate as a zero-sized value: comparisons are equal, hashing writes nothing meaningful beyond type-level behavior, and `Default`/`Clone` return `PhantomData`.

## Dependencies

The file depends on `UnsafeCell` for `Freeze` negative impls, `UnsafePinned` for `UnsafeUnpin`, `TrivialClone`, `cmp`, `Debug`, `Hash`, and `Hasher`. It imports and re-exports `marker/variance.rs` when `phantom_variance_markers` is enabled. It also depends heavily on compiler attributes such as `#[lang]`, `#[rustc_deny_explicit_impl]`, `#[rustc_builtin_macro]`, `#[rustc_diagnostic_item]`, `#[fundamental]`, and auto-trait machinery.

## Integration Points

`core::mem` consumes `DiscriminantKind`, `Destruct`, `SizedTypeProperties` supertraits, and marker traits for safety bounds. Pointer, pin, async, const generics, pattern matching, trait object coercions, and thread-safety diagnostics all integrate with these definitions by lang item name. Public documentation and compiler diagnostics rely on the exact diagnostic attributes, and the comment notes that `minicore` mirrors these attributes for consistent errors.

## Risks

Changing any lang item name, trait bound, negative impl, or explicit impl policy can affect the Rust type system globally. `Send`/`Sync`/`Freeze`/`Unpin` mistakes are soundness-critical. `PhantomData` encodes ownership, variance, drop-check, and auto-trait behavior without storing data, so even "documentation-looking" changes can alter unsafe-code assumptions if fields or reprs changed. The sized hierarchy and `UnsafeUnpin` are unstable and compiler-sensitive. The `ConstParamTy_` duplicate `&T` impl appears intentional/local but should be treated carefully because const generic eligibility is compiler-coupled.

## Test/Build Signals

Signals are mostly compiler and library tests rather than local unit tests. Relevant checks include rustc trait solving tests for `Send`, `Sync`, `Unpin`, `Sized`, `Unsize`, const generics, dyn compatibility, and built-in derives; libcore doctests for marker examples; UI tests for diagnostics and denied explicit impls; Miri/soundness tests for aliasing and pin behavior; and bootstrap builds that verify lang item wiring. Any edit should run the Rust library and compiler UI suites that cover marker traits, not just `core` compilation.
