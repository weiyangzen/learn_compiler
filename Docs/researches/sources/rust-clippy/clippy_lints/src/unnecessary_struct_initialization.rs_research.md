# Research: sources/rust-clippy/clippy_lints/src/unnecessary_struct_initialization.rs

## Purpose
Defines `UNNECESSARY_STRUCT_INITIALIZATION`, replacing struct literals that rebuild an identical struct from another value.

## Important APIs/Data Structures
Helpers include `base_is_suitable`, `same_path_in_all_fields`, `check_references`, `path_matches_base`, and `ident_without_range_desugaring`.

## Control Flow
`check_expr` matches struct expressions, ignores expansions, determines whether all fields come from the same source path and/or the base expression, validates reference and copy/mutability concerns, then suggests the original source expression.

## Dependencies
Uses HIR struct expressions/fields/paths, typeck results, parent expression lookup, mutability and copy helpers, snippets, and diagnostic suggestions.

## Integration Points
Registered as a late expression lint.

## Risks
Moving or borrowing the original value can differ from constructing a copy, especially in reference contexts or non-Copy deref cases; helper guards reduce known false positives.

## Test/Build Signals
Test `S { ..a }`, field-by-field `S { x: a.x }`, mixed base/fields, mutable/reference contexts, Copy vs non-Copy, range desugaring, empty structs, and macro spans.
