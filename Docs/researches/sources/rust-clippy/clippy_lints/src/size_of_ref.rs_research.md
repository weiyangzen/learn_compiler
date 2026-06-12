# Research: sources/rust-clippy/clippy_lints/src/size_of_ref.rs

## Purpose
Implements the `SIZE_OF_REF` suspicious lint. It warns when `size_of_val` is called with a reference to a reference, which usually measures the reference object rather than the intended pointee.

## Important APIs/Data Structures
`SizeOfRef` is a late lint declared with `declare_lint_pass!`. It relies on `peel_and_count_ty_refs` to count nested reference layers in the argument type.

## Control Flow
`check_expr` matches `size_of_val(arg)` calls by diagnostic item. It obtains the argument type from type checking and warns if peeling references finds more than one reference layer.

## Dependencies
The lint depends on Clippy diagnostic item resolution, type reference peeling utilities, rustc HIR call matching, and `span_lint_and_help`.

## Integration Points
It integrates with the standard/core `mem::size_of_val` diagnostic item rather than matching source paths, so aliases and imports still work.

## Risks
The lint provides help instead of a direct suggestion because the right fix may be to remove one `&`, dereference, or restructure a method receiver. It assumes double-reference arguments are almost always unintended.

## Test/Build Signals
No inline tests are present. UI tests should cover direct calls, imported calls, method receiver patterns like `&self`, aliases, and single-reference non-lints.
