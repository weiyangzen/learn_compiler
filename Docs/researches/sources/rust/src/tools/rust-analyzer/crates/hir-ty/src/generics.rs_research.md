# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/generics.rs

## Purpose

This file provides the `hir-ty` view of generic parameters for a definition, including limited parent generics. It defines the parameter ordering expected by the type solver/chalk-style lowering: parent parameters first, then an optional trait `Self` parameter, lifetimes, and type/const parameters. The utilities here are used by type lowering and inference to compute stable parameter IDs, indices, ownership, and provenance splits.

## Important APIs/Data Structures

- `generics(db, def)` constructs a `Generics` value for a `GenericDefId`, optionally including one parent owner if the definition is inside a trait or impl.
- `Generics<'db>` stores an `ArrayVec<SingleGenerics<'db>, 2>` containing parent and owner parameter groups.
- `SingleGenerics<'db>` couples a `GenericDefId`, its `GenericParams`, its `ExpressionStore`, and the number of preceding parameters.
- `SingleGenerics::iter` yields parameters in solver order for one owner: trait `Self` first when present, then lifetimes, then remaining type/const params.
- `Generics::iter_self_with_idx`, `iter_parent_id`, `iter_self_type_or_consts`, `iter_id`, `len`, `len_parent`, and `len_lifetimes_self` expose common traversal/count operations.
- `Generics::type_or_const_param_idx` and `lifetime_param_idx` compute solver indices for parameter IDs while accounting for parent offsets and trait `Self`.
- `Generics::provenance_split` summarizes owner-local parameter counts by provenance: trait self, list type params, const params, argument-position `impl Trait`, lifetimes, and parent total.
- `parent_generic_def` identifies a trait or impl container for functions, type aliases, and consts.

## Control Flow

`generics` first asks `parent_generic_def` whether the requested definition has a generic parent. For member functions, associated consts, and associated type aliases, that can be the containing trait or impl. If present, it loads the parent's `GenericParams` and store with `GenericParams::with_store`, pushes a parent `SingleGenerics` with zero preceding parameters, and records the parent parameter count as the owner offset. It then loads and pushes the owner params with that offset.

Iteration methods preserve the documented ordering. For a trait owner, `trait_self_and_others` splits the first type-or-const parameter as the implicit/explicit `Self` parameter. `SingleGenerics::iter` chains optional trait self, lifetimes, and remaining type/const params. `iter_with_idx` zips that stream with `preceding_params_len..`, making parent offsets part of every yielded index.

Index lookup first finds the owning `SingleGenerics`. Type/const indices special-case trait `Self` at local self ID to use the owner's starting offset; all other type/const params are offset by owner lifetimes after the optional trait self layout. Lifetime indices offset by preceding params and the optional trait self slot.

## Dependencies

This file depends on `hir_def` generic IDs, generic parameter data, item containers, lookup APIs, expression stores, and `GenericParams` layout. `arrayvec::ArrayVec` encodes the design assumption that only one parent layer is modeled here. It does not depend on the type solver directly, but its ordering and index calculations are consumed by lower/infer code that builds solver generic arguments.

## Integration Points

The main integration point is `crate::generics::generics`, used by inference contexts and type lowering to resolve generic parameter scopes. Dyn compatibility uses `GenericParams::of` directly for some checks, but solver-facing lowering uses this module's ordering. `Generics::store` and `SingleGenerics::store` connect generic params to the expression store needed for defaults and const expressions. `parent_generic_def` ties generic scoping to `hir_def` containers for associated items.

## Risks

The representation only stores up to a parent and owner, so any future language feature or lowering model requiring deeper generic chains would need redesign. Correctness depends on `GenericParams` reserving trait `Self` as the first type-or-const parameter for traits. Off-by-one bugs in `type_or_const_param_idx` or `lifetime_param_idx` would corrupt solver substitutions broadly. The deprecated `Generics::empty` can create misleading generics and is explicitly warned against. `parent_generic_def` only considers function, type alias, const, and static/member cases present in the current model.

## Test/Build Signals

There are no tests in this file, but it exposes `Generics::iter` only under `cfg(test)`, implying unit coverage elsewhere can assert ordering. Build signals come from downstream type lowering and inference: incorrect parameter order usually appears as substitution mismatches, wrong generic argument counts, failed associated item inference, or spurious diagnostics involving trait `Self`, lifetimes, const params, and argument-position `impl Trait`.
