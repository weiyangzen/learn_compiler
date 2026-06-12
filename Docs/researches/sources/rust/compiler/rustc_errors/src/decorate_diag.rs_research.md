# Research: sources/rust/compiler/rustc_errors/src/decorate_diag.rs

## Purpose
This file provides compatibility and buffering types for early lint diagnostics that must be stored before lint levels are fully available. It lets callers defer diagnostic construction while preserving lint identity, AST node ownership, spans, and optional access to external context.

## Important APIs and data structures
`DecorateDiagCompat` wraps a boxed closure of shape `for<'a> FnOnce(DiagCtxtHandle<'a>, Level, &dyn Any) -> Diag<'a, ()>`. Its `From<D>` implementation adapts normal `Diagnostic<'a, ()>` values into that closure form. `BufferedEarlyLint` stores an optional `MultiSpan`, `NodeId`, `LintId`, and decoration callback. `LintBuffer` is an `FxIndexMap<NodeId, Vec<BufferedEarlyLint>>`.

## Control flow
Callers add buffered lints with `buffer_lint`, `dyn_buffer_lint`, or `dyn_buffer_lint_any`; each method converts the lint to a `LintId`, records the node and span, and stores a decoration closure. Later compilation stages call `take(NodeId)` to remove and process lints for a node. `add_early_lint` is the common insertion path.

## Dependencies
The file depends on AST `NodeId`, lint definitions `Lint` and `LintId`, `MultiSpan`, and diagnostic construction types from `rustc_errors`. It deliberately avoids depending on `rustc_session`; the `&dyn Any` argument is a dependency escape hatch for callers that can downcast to session-specific context outside this crate.

## Integration points
The buffer integrates early parsing/AST lint discovery with later lint-level computation. It is re-exported from `lib.rs` as `BufferedEarlyLint`, `DecorateDiagCompat`, and `LintBuffer`, allowing session and lint infrastructure to share the deferred representation without making `rustc_errors` depend on higher-level crates.

## Risks
The boxed `FnOnce` means buffered diagnostics are single-use and must be consumed carefully. `swap_remove` in `take` can change map ordering, and a FIXME questions whether that is correct. The `&dyn Any` context weakens type safety; incorrect downcasts are deferred to consumers. Because diagnostics are buffered, missing a later `take` can silently lose or delay user-facing lint output depending on caller behavior.

## Test/build signals
There are no local tests. Build signal comes from trait bounds on the closure types and downstream lint/session code. Behavioral signal is mostly compiler lint UI tests that verify early lints are emitted with correct levels, spans, and decorations.
