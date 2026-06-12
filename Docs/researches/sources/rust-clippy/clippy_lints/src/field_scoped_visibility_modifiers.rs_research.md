# Research: sources/rust-clippy/clippy_lints/src/field_scoped_visibility_modifiers.rs

## Purpose
Implements `FIELD_SCOPED_VISIBILITY_MODIFIERS`, warning on struct fields with scoped visibility such as `pub(crate)` or `pub(super)`.

## Important APIs/Data Structures
The pass is an `EarlyLintPass` over AST `ItemKind::Struct` and field `VisibilityKind::Restricted`.

## Control Flow
`check_item` ignores non-struct items. It iterates struct fields, selects restricted visibilities, and skips `pub(self)` because it is equivalent to private. Other scoped visibilities emit a restriction lint on the visibility span with help suggesting private fields plus scoped accessor methods.

## Dependencies
Depends on rustc AST item/visibility APIs, early lint context, and the `SelfLower` keyword symbol.

## Integration Points
This is purely syntactic and does not require type checking. It enforces encapsulation policy at parse/AST time.

## Risks
Tuple struct and named struct fields share field iteration; visibility spans must be correct for both. `pub(in self::...)` handling depends on the first path segment check.

## Test/Build Signals
Tests should cover `pub(crate)`, `pub(super)`, `pub(in path)`, `pub(self)`, private/public fields, tuple structs, non-struct items, and macro-generated structs.
