# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/non_exhaustive_let.rs

## Purpose
This handler reports `let` statements whose pattern is refutable and which do not already provide a `let else` branch. It also offers a fix that appends an appropriate `else` block.

## Important APIs/data structures
The input is `hir::NonExhaustiveLet` with a pattern pointer and uncovered-pattern display text. The fix path uses `hir::Semantics`, `ast::LetStmt`, `Either<ast::AnyHasLoopBody, Either<ast::Fn, ast::ClosureExpr>>`, `TryEnum`, `TextEdit`, `SourceChange`, and `Assist`.

## Control flow
`non_exhaustive_let` emits `E0005` at the pattern and includes `d.uncovered_patterns` in the message. `fixes` resolves the pattern to its `let` statement, finds the nearest containing loop, function, or closure, chooses early-exit text, and refuses to alter statements that already have `else`. It then inserts ` else { ... }` before an existing semicolon or at statement end, adding a semicolon if the original statement lacks one.

## Dependencies
The handler depends on semantic ancestor walking across macro-aware syntax, function/closure return-type queries, and `ide_db::ty_filter::TryEnum` to recognize `Option` and `Result` return contexts.

## Integration points
Diagnostics are rustc-compatible hard errors (`E0005`) and fixes flow through the common `fix` helper. The fix text contains snippets (`$0`) for unknown return values or `Err($0)`, so it integrates with editor snippet handling where supported.

## Risks
The early-exit heuristic is intentionally simple: loops use `continue`, unit contexts use `return`, `Option` uses `return None`, `Result` uses `return Err($0)`, and other non-unit contexts use `return $0`. Incorrect or unknown return types can produce a less precise fix. Original-file mapping around macros and semicolon detection is another sensitive area.

## Test/build signals
Tests cover exhaustive versus non-exhaustive options, blocks and async/unsafe contexts, uninhabited cases, `let else` suppression, fixes in unit, `Option`, and `Result` functions, and complex deref/associated-type exhaustiveness cases.
