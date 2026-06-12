# Research: sources/rust/compiler/rustc_type_ir/src/ty_info.rs

## Purpose

This file defines a small wrapper that stores an interned type-like value together with cached type metadata. The wrapper avoids recomputing `TypeFlags` and the outer exclusive binder when clients repeatedly inspect a type internee.

## Important APIs/data structures

- `WithCachedTypeInfo<T>` contains:
  - `internee: T`, the wrapped type representation.
  - `flags: TypeFlags`, cached fast-access type flags.
  - `outer_exclusive_binder: DebruijnIndex`, the exclusive binder depth covering late-bound content.
- `Deref<Target = T>` exposes the wrapped internee.
- `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, and nightly `StableHash` all delegate only to `internee`.
- `GenericTypeVisitable` is derived for generic visiting support.

## Control flow

There is no algorithmic control flow. The wrapper participates in comparisons, ordering, hashing, and dereferencing as if it were the underlying internee. Cached fields are intentionally ignored for equality and hashing because they duplicate information derivable from `internee`.

## Dependencies

The file depends on `TypeFlags`, `DebruijnIndex`, standard comparison/hash traits, `Deref`, and nightly stable hashing support.

## Integration points

Interned type representations can embed or wrap `WithCachedTypeInfo` to make `flags()` and binder-depth queries cheap. By delegating identity operations to `internee`, it remains compatible with interning and query-key semantics where cached metadata must not affect identity.

## Risks

The cached fields must remain consistent with `internee`; equality and hashing will not detect stale metadata. Code should use public type APIs such as `Ty::flags()` rather than depending directly on the fields, as the comments say the fields may be removed. Miscomputing `outer_exclusive_binder` can affect escaping-bound-variable checks.

## Test/build signals

Signals include type visiting/folding tests, interning/hash consistency, stable hashing on nightly, and compiler assertions around escaping bound variables and type flags. Performance-sensitive builds can reveal regressions if cached metadata is not populated or used correctly.
