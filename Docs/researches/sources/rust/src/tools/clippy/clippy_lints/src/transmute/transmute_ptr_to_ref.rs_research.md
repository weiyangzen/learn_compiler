# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/transmute_ptr_to_ref.rs

## Purpose
Implements `TRANSMUTE_PTR_TO_REF`, suggesting explicit raw-pointer dereference patterns instead of transmuting a raw pointer into a reference.

## Important APIs/Data Structures
The helper uses source/destination types, an argument `Sugg`, the transmute path, and MSRV. `get_explicit_type` extracts the destination referent type from explicit `transmute<Foo, &Bar>` syntax when available.

## Control Flow
When `from_ty` is raw pointer and `to_ty` is reference, it emits a diagnostic. It chooses `&*` or `&mut *` based on reference mutability, prefers `.cast::<T>()` when sized and MSRV allows, handles explicit destination type snippets, and falls back to `as *const/*mut T` casts.

## Dependencies
Uses Clippy MSRV/source/suggestion utilities, rustc HIR generic args and type syntax, raw pointer/reference type inspection, sized checks, and erased-region detection.

## Integration Points
Called from `transmute/mod.rs` with the original transmute path and possibly single-field-struct-adjusted source type/suggestion.

## Risks
Raw-pointer dereference remains unsafe and suggestions can be tricky for unsized targets or erased regions; applicability is lowered in those cases. Explicit type extraction only handles reference destination generic syntax.

## Test/Build Signals
Tests should cover const and mut refs, explicit and inferred destination types, sized and unsized referents, MSRV `.cast` availability, erased regions, pointer wrappers, and mismatched pointee types.
