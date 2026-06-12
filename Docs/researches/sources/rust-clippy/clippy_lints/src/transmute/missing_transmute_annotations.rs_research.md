# Research: sources/rust-clippy/clippy_lints/src/transmute/missing_transmute_annotations.rs

## Purpose
Implements the helper for the `MISSING_TRANSMUTE_ANNOTATIONS` suspicious lint. It warns when `transmute` is called without fully explicit source and destination generic arguments, unless surrounding type annotations make the destination clear.

## Important APIs/Data Structures
The exported `check` accepts the resolved transmute path, argument, inferred source/destination types, and expression `HirId`. Helpers include `get_parent_local_binding_ty`, `is_function_block`, `ty_cannot_be_named`, and `maybe_name_by_expr`.

## Control Flow
`check` skips nonlocal macro spans and returns early when both generic args are present and not inferred. It suppresses cases where the transmute initializes a local with an explicit non-`_` type annotation, and cases where the transmute is the whole function tail expression. Otherwise it lints the path segment and suggests `transmute::<from, to>` when both types are nameable, or provides help about naming opaque/inherent alias types.

## Dependencies
The helper depends on HIR parent iteration, generic argument inspection, local let statements, type kinds for opaque/inherent aliases, source-text access, and diagnostic suggestions.

## Integration Points
It is invoked from `transmute/mod.rs` with inferred `from_ty` and `to_ty`. Its suppression rules intentionally coordinate with type annotations in surrounding source so users are not forced to duplicate clear type information everywhere.

## Risks
The lint cannot always name inferred types, especially opaque or inherent alias types. The explicit-function-tail suppression assumes the function signature provides enough destination context.

## Test/Build Signals
No inline tests are present. UI tests should cover bare transmute, partially inferred generics, explicit generics, local annotated lets, `let x: _`, tail expressions, opaque types, and macro-origin paths.
