# Research: sources/rust-clippy/clippy_lints_internal/src/collapsible_span_lint_calls.rs

## Purpose

This internal Clippy lint detects simple `span_lint_and_then` calls whose callback only emits one `span_suggestion`, `span_help`, `help`, `span_note`, or `note`. It suggests replacing those verbose callbacks with the wrapper helpers `span_lint_and_sugg`, `span_lint_and_help`, or `span_lint_and_note`.

## Important APIs/Data Structures

The file declares `COLLAPSIBLE_SPAN_LINT_CALLS` and registers `CollapsibleCalls` as a late lint pass. `AndThenSnippets` stores snippets for the original `span_lint_and_then` arguments, while `SpanSuggestionSnippets` stores help text, replacement text, and applicability from a `span_suggestion` callback. Helper functions build replacement calls and emit suggestions through `span_lint_and_sugg`.

## Control Flow

`check_expr` exits when the lint is allowed, then pattern matches calls with five arguments where the callee matches `internal_paths::SPAN_LINT_AND_THEN`. It requires the fifth argument to be a closure whose body peels to a single method call on a diagnostic receiver. The pass compares the lint span argument against span-bearing callback arguments with `SpanlessEq::deny_side_effects`, extracts source snippets with the call-site syntax context, and dispatches by method name to the relevant suggestion builder.

## Dependencies

The implementation depends on `clippy_utils::diagnostics`, `clippy_utils::source`, `SpanlessEq`, `is_lint_allowed`, `peel_blocks_with_stmt`, `sym`, and the local `internal_paths` lookup table. It also uses rustc HIR, lint, span, and diagnostics types.

## Integration Points

`lib.rs` registers `CollapsibleCalls` as a late pass. The lint is tightly coupled to the signatures of `clippy_utils::diagnostics::span_lint_and_then`, `span_lint_and_sugg`, `span_lint_and_help`, and `span_lint_and_note`; comments in `diagnostics.rs` explicitly warn that signature changes must update this lint.

## Risks

The lint depends on exact HIR shapes and method names, so new diagnostic methods or changed wrapper signatures can silently miss opportunities. Suggestions are only safe when snippets are recoverable and spans match semantically; macro hygiene and side effects are mitigated but remain the main risk. It only handles a single statement closure.

## Test/Build Signals

Build signals come from compiling the internal lints crate and from UI tests that exercise internal lint warnings. Good tests should cover span and non-span help/note cases, `span_suggestion`, allowed lint suppression, and macro-expanded call sites.
