# Research: sources/rust/library/core/src/ops/deref.rs

## Purpose

`deref.rs` defines the dereference traits used by `*`, deref coercions, method lookup, and arbitrary self types. It also contains marker traits the compiler uses to reason about pure dereferencing and method receiver eligibility.

## Important APIs/Data Structures

- `Deref` lang-item trait with associated `Target` and `deref(&self)`.
- `DerefMut` lang-item trait extending `Deref` with `deref_mut(&mut self)`.
- Built-in impls for `&T` and `&mut T`, plus a negative impl preventing `&T: DerefMut`.
- Unsafe marker `DerefPure` for deref implementations suitable for deref patterns.
- `Receiver` with associated `Target`, used by arbitrary self types.
- `LegacyReceiver`, a hidden transitional receiver marker for standard pointer receiver forms.

## Control Flow

Explicit `*v` and implicit deref coercions call `Deref::deref` or `DerefMut::deref_mut` depending on context. Reference impls are identity-like: `&T` dereferences to `T`, and `&mut T` dereferences to `T` for both immutable and mutable contexts. `Receiver` is blanket-implemented for every `P` that implements `Deref<Target = T>`, letting method lookup walk smart-pointer receiver chains. `LegacyReceiver` is implemented only for shared and mutable references in this file.

## Dependencies

The file depends on `crate::marker::PointeeSized`, compiler lang items for deref and receiver behavior, const trait infrastructure, and diagnostic items consumed by type checking and error reporting.

## Integration Points

`ops::mod.rs` reexports `Deref`, `DerefMut`, `DerefPure`, `Receiver`, and `LegacyReceiver`. The compiler uses these traits in dereference expressions, autoderef, method resolution, coercions, pattern matching experiments, and arbitrary self type checking. Smart pointers in other core/alloc modules implement these traits to participate in those language features.

## Risks

`Deref` is unusually high impact because the compiler inserts calls implicitly. Fallible, expensive, or surprising implementations can create confusing behavior and may affect method resolution. Unsafe code must not assume deref methods are infallible unless a stronger contract applies. `DerefPure` is unsafe and perma-unstable because incorrect purity claims can make deref patterns unsound. Receiver blanket impls must remain aligned with compiler method lookup to avoid accepting invalid self receiver types.

## Test/Build Signals

Signals include tests for deref coercion, mutable deref coercion, autoderef method lookup, negative `DerefMut` behavior for shared references, const deref trait usage, and arbitrary self type receiver chains. Compiler UI tests should cover diagnostic item use and feature gates for `deref_pure_trait`, `arbitrary_self_types`, and `legacy_receiver_trait`.
