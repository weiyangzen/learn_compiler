# Research: sources/rust/compiler/rustc_type_ir/src/opaque_ty.rs

## Purpose

`opaque_ty.rs` defines the key used to identify an opaque type definition together with the generic arguments captured for a specific defining use. It also provides helpers for iterating and rewriting captured lifetime arguments according to variance.

## Important APIs/Data Structures

- `OpaqueTypeKey<I>` contains `def_id: I::LocalOpaqueTyId` and `args: I::GenericArgs`.
- `iter_captured_args(cx)` yields `(index, arg)` pairs for invariant captured arguments and skips bivariant lifetime args.
- `fold_captured_lifetime_args(cx, f)` applies a region-mapping callback to captured lifetime args that are not bivariant.

## Control Flow

Both helpers query `cx.variances_of(def_id)`, zip arguments with variances, and branch on argument kind plus variance. `iter_captured_args` returns only invariant captures and panics on unexpected non-lifetime bivariant cases. `fold_captured_lifetime_args` rebuilds the generic argument list after transforming relevant lifetime arguments.

## Dependencies

The file depends on `Interner`, `GenericArgs`, `GenericArgKind`, variance constants, and the `inherent::*` conversion traits. It derives generic visit/fold support.

## Integration Points

`OpaqueTypeKey` appears in `InferCtxtLike` opaque-type storage APIs and in `Interner::mk_predefined_opaques_in_body`. Solver and borrowck/typeck modes use it to track which hidden type belongs to which local opaque definition and captured arguments.

## Risks

Variance handling must match opaque capture rules. A wrong panic condition or skipped argument can corrupt hidden type identity. The helpers assume `variances_of` and `args` are aligned and that only bivariant lifetimes can be skipped.

## Test/Build Signals

Signals include opaque type tests with captured lifetimes, bivariant lifetime parameters, hidden type registration, borrowck/typeck opaque modes, and debug assertions or panics for malformed variance/argument combinations.
