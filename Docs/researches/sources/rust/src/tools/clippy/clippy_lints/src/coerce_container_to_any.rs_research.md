# Research: sources/rust/src/tools/clippy/clippy_lints/src/coerce_container_to_any.rs

## Purpose
This file implements `COERCE_CONTAINER_TO_ANY`, warning when a reference to a container such as `Box<dyn Any>` is coerced to `&dyn Any` instead of referencing the contained dynamic value.

## Important APIs/data structures
The pass uses `is_ref_dyn_any` and `is_dyn_any` to recognize `&dyn Any`. It inspects coercion adjustments, especially deref and pointer coercion steps, to identify container-to-dyn-Any conversions.

## Control flow
`check_expr` looks for expressions whose adjusted type is a reference to `dyn Any` while the original expression type is a reference to a container that dereferences toward `dyn Any`. It counts dereference depth and builds a suggestion like `&*x` or `&**x`, preserving mutability through the reference prefix.

## Dependencies
It depends on rustc type adjustments, pointer coercions, dynamic trait predicates, `Any` diagnostic item symbols, HIR expressions, `Sugg`, and diagnostics.

## Integration points
It is a standalone late expression lint and relies on type-checker adjustments, so it catches implicit coercions rather than explicit syntax only.

## Risks
The suggested dereference depth must exactly match the adjustment chain. Applicability is maybe-incorrect because user intent may be to treat the container itself as `Any`.

## Test/build signals
Tests should cover `Box<dyn Any>`, references with different mutability, nested containers, direct `&dyn Any`, intentional container `Any`, and suggestion formatting.
