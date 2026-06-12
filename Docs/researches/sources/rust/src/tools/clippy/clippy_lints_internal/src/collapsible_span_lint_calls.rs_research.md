# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/collapsible_span_lint_calls.rs

## Purpose
This internal lint detects simple `span_lint_and_then` calls whose diagnostic closure only adds a suggestion, help, or note, and recommends the shorter `span_lint_and_sugg`, `span_lint_and_help`, or `span_lint_and_note` wrappers.

## Important APIs/Data Structures
The main pass is `CollapsibleCalls`, declared with `declare_lint_pass!` for `COLLAPSIBLE_SPAN_LINT_CALLS`. `AndThenSnippets` stores snippets for the original lint call arguments, and `SpanSuggestionSnippets` stores snippets from `diag.span_suggestion(...)`. Helper functions build replacement strings and emit suggestions through `span_lint_and_sugg`.

## Control Flow
`check_expr` first respects lint-level allowances with `is_lint_allowed`. It pattern-matches a five-argument call to `span_lint_and_then`, verifies the final argument is a closure, peels a one-statement body, and inspects the single diagnostic method call. It then checks for `span_suggestion`, `span_help`, `span_note`, `help`, or `note`; span-specific cases require the diagnostic span to be side-effect-free equivalent to the lint span.

## Dependencies
The pass depends on `clippy_utils` diagnostics/source helpers, `SpanlessEq`, `peel_blocks_with_stmt`, and `internal_paths::SPAN_LINT_AND_THEN`. It uses HIR expression kinds and rustc `Applicability`, `Span`, and `SyntaxContext`.

## Integration Points
The lint is registered in `clippy_lints_internal/src/lib.rs` as a late pass. It also relies on stable signatures in `clippy_utils::diagnostics`; comments there explicitly mention this lint when wrapper function signatures change.

## Risks
Incorrect snippet context or side-effect comparison could generate misleading machine-applicable suggestions. The matcher is intentionally narrow, so more complex closures are skipped rather than transformed.

## Test/Build Signals
Build success requires the wrapper signatures and `internal_paths` lookup to stay synchronized. UI tests for internal lints should cover span and non-span help/note cases plus suggestion applicability.
