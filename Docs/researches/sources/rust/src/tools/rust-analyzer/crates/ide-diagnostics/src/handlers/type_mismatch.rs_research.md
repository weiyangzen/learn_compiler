# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/type_mismatch.rs

## Purpose
This handler reports expression or pattern type mismatches and provides several context-sensitive fixes for common Rust mistakes: missing references, missing `Ok`/`Some`, unnecessary wrappers, stray semicolons, and `&str` to `String` conversions.

## Important APIs/data structures
It consumes `hir::TypeMismatch<'_>`, uses `hir::Type`, `CallableKind`, `ClosureStyle`, `FamousDefs`, `InFile<AstPtr<ast::Expr>>`, `SourceChangeBuilder`, `TextEdit`, syntax AST editors, and `Assist`. Diagnostics use rustc hard error `E0308`.

## Control flow
`type_mismatch` suppresses unknown expected/actual types, adjusts display ranges for salient tokens in large expressions, and formats expected/found types. `fixes` only runs expression-specific fixes when the diagnostic points at an expression. `add_reference` inserts `&` or `&mut` if the referenced actual type can coerce to expected. `add_missing_ok_or_some` recognizes core `Result`/`Option` and wraps expressions or inserts unit tails. `remove_unnecessary_wrapper` removes `Ok`/`Some` when the expected type is the inner type. `remove_semicolon` deletes a semicolon when a block accidentally returns unit. `str_ref_to_owned` adds `.to_owned()` for `&str` to `String`.

## Dependencies
The handler depends heavily on semantic type operations (`could_coerce_to`, `could_unify_with`, ADT/enum detection, callable returns), famous-def resolution for `Option`/`Result`, original-file mapping, and syntax editing.

## Integration points
It is a central rustc-compatible diagnostic handler and produces multiple assists under one diagnostic. It integrates with snippet placeholders for some wrapper insertions and with AST editors for structurally sensitive wrapper removal.

## Risks
Type-driven fixes can be over-eager if coercion or unification is approximate. Famous-def lookup requires the relevant core types in scope. Macro calls are explicitly unsupported for some transformations. The `String` fix uses a display-string comparison rather than robust type identity, which is noted as a FIXME.

## Test/build signals
The large test module covers reference insertion, mutable references, `Ok`/`Some` wrapping, unit block insertion, wrapper removal, semicolon removal, string conversion, range adjustment, unknown-type suppression, dyn trait display, and several no-fix cases.
