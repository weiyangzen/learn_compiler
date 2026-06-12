# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/remove_trailing_return.rs

## Purpose
This handler implements the weak diagnostic for redundant trailing `return` expressions at the end of functions or closures and provides a fix that removes the `return` keyword and semicolon.

## Important APIs/data structures
It consumes `hir::diagnostics::RemoveTrailingReturn`, uses `FileRange`, `ExpandDatabase`, `ast::ReturnExpr`/`ExprStmt`, `TextEdit`, `SourceChange`, `Assist`, `adjusted_display_range`, and the shared `fix` helper. The diagnostic code is `DiagnosticCode::Clippy("needless_return")`.

## Control flow
The entry point ignores macro-file diagnostics, adjusts the display range to the containing expression statement when possible, and emits a stable weak diagnostic. `fixes` resolves the return expression, maps either the containing statement or return node to the original file, ensures the mapped file matches the diagnostic source, replaces the whole range with the returned expression text or an empty string for bare `return`, and attaches one fix.

## Dependencies
The handler depends on HIR's remove-trailing-return analysis, semantic original-range mapping, and syntax AST structure around return expressions.

## Integration points
It exposes a Clippy-compatible diagnostic through rust-analyzer and uses standard IDE source changes. Disabled-diagnostic tests show that this handler participates in diagnostics filtering.

## Risks
Macro expansion is skipped because allow-handling and editing generated code are unsafe. Formatting is text-preserving rather than AST-normalizing, so unusual comments or whitespace around the return expression can be sensitive. The file-id check prevents cross-file macro edits.

## Test/build signals
Tests cover functions, closures, unit returns, match/if/tail contexts, try expressions, disabled diagnostics, and fix output for many trailing-return shapes.
