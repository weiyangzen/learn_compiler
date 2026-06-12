# Research: sources/rust-clippy/clippy_lints/src/unused_result_ok.rs

## Purpose
Implements the `UNUSED_RESULT_OK` restriction lint, detecting semicolon statements where `Result::ok()` is called solely to silence `#[must_use]`.

## Important APIs/Data Structures
`UnusedResultOk` is a late lint pass. It uses `span_lint_and_sugg` plus `snippet_with_context` to suggest `let _ = <receiver>` in place of `<receiver>.ok()`.

## Control Flow
`check_stmt` filters to semicolon statements, matches zero-argument `.ok()` method calls, verifies the receiver type is the diagnostic `Result`, excludes external macros, then emits a MaybeIncorrect suggestion based on the receiver snippet.

## Dependencies
Depends on `clippy_utils` diagnostics/source snippets, rustc HIR statement/expression kinds, `sym::ok`, typeck diagnostic items, and lint context source-map checks.

## Integration Points
Runs during late statement traversal and complements rustc's `unused_must_use` behavior by flagging a specific misleading suppression pattern.

## Risks
The lint intentionally only handles bare statement calls. Context-sensitive suggestions can be MaybeIncorrect if snippets need parentheses or if comments/macros interfere, and method-name matching relies on the receiver type check to avoid non-Result `.ok()` calls.

## Test/Build Signals
Tests should cover `some_result().ok();`, non-statement uses, macro-origin code, non-Result `.ok()`, and suggestion formatting. Build signals are ordinary Clippy late-pass compilation.
