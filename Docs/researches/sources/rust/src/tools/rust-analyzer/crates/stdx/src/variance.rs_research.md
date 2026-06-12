# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/variance.rs

## Purpose
This file provides a local copy of Rust phantom variance marker APIs. It defines zero-sized marker types for covariant, contravariant, and invariant type and lifetime parameters, plus a `variance()` constructor helper.

## Important APIs/Data Structures
The public marker types are `PhantomCovariant<T>`, `PhantomContravariant<T>`, `PhantomInvariant<T>`, `PhantomCovariantLifetime<'a>`, `PhantomContravariantLifetime<'a>`, and `PhantomInvariantLifetime<'a>`. The public `Variance` trait is sealed through `sealed::Sealed`, and `variance<T>() -> T` constructs any supported marker through the sealed `VALUE` constant.

The `phantom_type!` and `phantom_lifetime!` macros generate the marker structs and common trait impls. Type markers implement `Default`, `Debug`, `Clone`, `Copy`, equality, ordering, and hashing manually; lifetime markers derive most of those traits and implement `Debug` manually.

## Control Flow
There is no runtime-heavy control flow. Macro expansion generates the marker definitions and trait impls. `variance()` returns `T::VALUE`, which is supplied by the sealed impl for each marker. `Debug` for type markers uses `type_name::<T>()`; lifetime marker debug prints only the marker type name.

## Dependencies
The file depends only on standard-library modules: `std::any::type_name`, `std::cmp::Ordering`, `std::fmt`, `std::hash`, and `std::marker::PhantomData`.

## Integration Points
Other crates in this source tree can import these marker types through `stdx` to encode intended variance without depending on unstable standard-library variance markers. The sealed trait limits `variance()` to the known marker family defined here.

## Risks
The file intentionally mirrors a standard-library API, so drift from upstream semantics or docs is the primary risk. The macro-generated type markers use a `where T: ?Sized` clause on each struct and impl, so future edits must preserve support for unsized parameters. Hashing intentionally writes no bytes, making all values of a marker type hash identically; this is correct for zero-sized marker values but should not be changed casually.

## Test/Build Signals
There are no local tests in this file. Build coverage comes from compiling crates that use `stdx::variance` and from trait bounds exercised by downstream callers. Useful signals are `cargo check` or test runs for crates importing these marker types.
