# Research: sources/rust/src/tools/rustfmt/src/rewrite.rs

## Purpose
This file defines the common rewriting abstraction and shared formatting context used across rustfmt AST nodes.

## Important APIs/data structures
`Rewrite` is the core trait for converting an AST node into text under a `Shape`. `RewriteResult` is `Result<String, RewriteError>`. `RewriteError` classifies skip, max-width, macro, and unknown failures. `RewriteContext` carries parse session, config, snippet provider, macro flags, indentation override flags, report data, skip context, and skipped ranges. `InsideMacroGuard` restores macro state on drop.

## Control flow
Implementations call `rewrite` or `rewrite_result` with a context and width budget. Helper trait `RewriteErrorExt` converts `Option` failures into typed errors. The context exposes snippet lookup, block-indent mode, budget calculation, and macro entry/exit state management.

## Dependencies
It depends on `Config`, `ParseSess`, `Shape`, `SnippetProvider`, `SkipContext`, and `FormatReport`.

## Integration points
Nearly every formatter module implements or consumes `Rewrite`. `RewriteContext` is passed through expression, item, pattern, type, macro, list, and statement formatting paths.

## Risks
Because the context uses interior mutability, nested rewrites must restore flags correctly. Misclassifying errors can affect fallback behavior, macro failure reporting, and skipped-range tracking.

## Test/build signals
Signals include broad rustfmt formatting tests, macro rewrite failure reporting, max-width failure paths, nested macro formatting, and visual-to-block indentation fallback behavior.
