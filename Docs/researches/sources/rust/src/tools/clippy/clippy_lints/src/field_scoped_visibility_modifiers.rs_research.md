# Research: sources/rust/src/tools/clippy/clippy_lints/src/field_scoped_visibility_modifiers.rs

## Purpose
Implements `FIELD_SCOPED_VISIBILITY_MODIFIERS`, a restriction lint discouraging scoped field visibilities like `pub(crate)` or `pub(super)`.

## Important APIs/Data Structures
`FieldScopedVisibilityModifiers` is an `EarlyLintPass`. It inspects AST `ItemKind::Struct`, field visibility, and `VisibilityKind::Restricted` paths.

## Control Flow
`check_item` returns for non-structs, iterates fields, and lints restricted visibilities except `pub(self)`, which is equivalent to private. The diagnostic recommends private fields plus scoped accessor methods.

## Dependencies
Uses rustc AST item/visibility structures, early lint APIs, and Clippy diagnostics.

## Integration Points
Runs before type checking, so it catches syntax-level visibility regardless of later semantic use.

## Risks
This is a policy lint and may be inappropriate for crates intentionally exposing crate-internal fields. It only handles structs, not enum variant fields if those are represented differently in the AST path.

## Test/Build Signals
Tests should include `pub(crate)`, `pub(super)`, `pub(in path)`, `pub(self)`, private fields, public fields, tuple/named structs, and macro-generated field declarations.
