# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/replace_filter_map_next_with_find_map.rs

## Purpose
This handler reports the Clippy pattern `filter_map(...).next()` and suggests replacing it with `find_map(...)`.

## Important APIs/data structures
It consumes `hir::ReplaceFilterMapNextWithFindMap`, uses `InFile`, `ExpandDatabase`, syntax `ast::MethodCallExpr`, `TextEdit`, `SourceChange`, `Assist`, and the shared `fix` helper. The diagnostic code is `DiagnosticCode::Clippy("filter_map_next")`.

## Control flow
The entry point emits a stable diagnostic at the method-call expression and attaches fixes. The fix resolves the call expression, identifies the `filter_map` method name and the later `next` call syntax, replaces the first method name with `find_map`, and deletes the trailing `.next()` segment.

## Dependencies
The handler depends on HIR identifying the lintable method-call chain and on syntax/source mapping to locate method-name tokens in the original file.

## Integration points
It bridges a Clippy lint into IDE diagnostics and quick fixes. The source change is a simple single-file text edit.

## Risks
Method-call chains through macros or unusual formatting can fail to produce fixes. The handler relies on AST structure matching the expected `filter_map(...).next()` chain and should avoid changing unrelated `next` calls.

## Test/build signals
Tests verify diagnostics and fixes for ordinary chains, no-fix or no-diagnostic cases for similar method names, formatting variations, and multiple occurrences.
