# Research: sources/rust/tests/ui/parser/struct-lit-placeholder-or-empty-path.rs

## Purpose
This parser test verifies diagnostics for struct literal bodies that have no path and for placeholder `_` used as a struct literal path. It ensures the compiler gives targeted notes and helps rather than generic parse failures.

## Important APIs/Data Structures
The file contains only `main` with four malformed `let _ = ...` expressions. The tested forms are `{foo: (), bar: {} }`, `_ {foo: (), bar: {} }`, `{foo: ()}`, and `_ {foo: ()}`.

## Control Flow
The parser evaluates each initializer as an expression. When a braced field list appears without a path, it reports `struct literal body without path`; when `_` precedes the field list, it reports that placeholder paths are not allowed in struct literals.

## Dependencies
There are no external dependencies. The test depends on expression parsing, block-versus-struct-literal disambiguation, and diagnostics for placeholder paths.

## Integration Points
The UI annotations include primary errors, notes, and help messages. This makes the file an integration point for both parser classification and diagnostic wording around missing type names.

## Risks
Changes to block expression parsing can misclassify `{foo: ()}` as a malformed block instead of a pathless struct literal. Placeholder `_` handling may also move between parser and name resolution, changing diagnostic quality.

## Test/Build Signals
The build should fail with the annotated errors, notes, and helps for all four malformed expressions. Stable spans and help text are important because the test checks more than just error presence.
