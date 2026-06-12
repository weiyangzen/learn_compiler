# Research: sources/rust/compiler/rustc_lint/src/for_loops_over_fallibles.rs

## Purpose

`for_loops_over_fallibles.rs` warns when a `for` loop iterates over `Option` or `Result`. Such loops run zero or one times and are usually clearer as `if let`, `while let`, or `?`.

## Important APIs/Data Structures

The lint is `FOR_LOOPS_OVER_FALLIBLES`, implemented by `ForLoopsOverFallibles`. Helpers include `extract_for_loop`, `extract_iterator_next_call`, and `suggest_question_mark`. Diagnostics use `ForLoopsOverFalliblesDiag`, `ForLoopsOverFalliblesLoopSub`, `ForLoopsOverFalliblesQuestionMark`, and `ForLoopsOverFalliblesSuggestion`.

## Control Flow

`check_expr` first recognizes the HIR shape produced by `for` loop desugaring. It skips macro-generated pattern spans, resolves the iterated expression type, and accepts `Option`, `Result`, and references to `Option`. It builds suggestions for `if let` by default, `while let` when the expression is an `Iterator::next` call, and `?` when iterating over a `Result` inside a body that itself returns `Result` and the success type implements `IntoIterator`.

## Dependencies

The pass depends on HIR desugaring shapes, typeck result queries, diagnostic item recognition for `Option`, `Result`, and `IntoIterator`, `LangItem::IteratorNext`, trait obligation evaluation through `ObligationCtxt`, and source-map snippets for suggestions.

## Integration Points

The lint integrates with standard library `IntoIterator` implementations for `Option` and `Result`, the late-lint context for body return type checks, and rustfix suggestions generated from precise spans around `for`, pattern, and iterable expressions.

## Risks

The `extract_for_loop` matcher is tightly coupled to HIR desugaring. If desugaring changes, the lint can silently stop firing. The `?` suggestion is deliberately conditional because it is only valid in suitable `Result`-returning contexts.

## Test/Build Signals

Tests should cover loops over owned and referenced `Option`, loops over `Result`, iterator `.next()` loops, macro-generated loops, contexts where `?` is and is not valid, and HIR desugaring regressions.
