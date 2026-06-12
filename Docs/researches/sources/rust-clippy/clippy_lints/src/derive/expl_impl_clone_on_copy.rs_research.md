# Research: sources/rust-clippy/clippy_lints/src/derive/expl_impl_clone_on_copy.rs

## Purpose
This file implements the helper check for `EXPL_IMPL_CLONE_ON_COPY`. It reports explicit `Clone` implementations on types that are or can be `Copy`, where deriving `Clone` or removing `Copy` is usually clearer.

## Important APIs and Data Structures
- `check(cx, item, trait_ref, ty, adt_hir_id)` is the parent-called entry point.
- It uses rustc lang items for `Clone` and `Copy`.
- It analyzes ADT information, generic args, representation, and field safety.
- `fulfill_or_allowed` respects lint allowance and expectation state.

## Control Flow
The helper first verifies the current impl is for `Clone` and that the `Copy` lang item exists. It accepts only non-union ADTs. If the current instantiated type is not `Copy`, it searches local `Copy` impls for the same ADT when generics are present. It then ensures generic type arguments implement `Clone`, rejects packed ADTs with type or const parameters, and rejects ADTs with unsafe fields because these cannot derive `Clone` automatically. If the lint is not allowed, it emits help suggesting deriving `Clone` or removing `Copy`.

## Dependencies
The file uses Clippy diagnostics, `fulfill_or_allowed`, and type utilities `implements_trait` and `is_copy`. Rustc dependencies include HIR items and trait refs, HIR IDs, ADT types, generic argument kinds, lang items, and representation metadata.

## Integration Points
This file is a helper in the parent `derive` module and imports `EXPL_IMPL_CLONE_ON_COPY`. It depends on the parent pass to supply the trait impl context and ADT HIR ID.

## Risks
Deriving `Clone` can add bounds or be disallowed for packed or unsafe-field types, so the guard conditions are important. Generic `Copy` detection is conservative and may miss non-local or complex impl scenarios. Unions are skipped because they cannot derive `Clone`.

## Test and Build Signals
Tests should cover simple `Copy` structs, generic types, local `Copy` impls, types whose generic args lack `Clone`, packed structs, unsafe fields, unions, allow/expect attributes, and explicit `Clone` impl spans. Build signals include rustc ADT field safety and representation API changes.
