# Research: sources/rust-clippy/clippy_utils/src/diagnostics.rs

## Purpose

`diagnostics.rs` provides Clippy wrappers around rustc diagnostic emission. The wrappers standardize messages, documentation links, lint-node handling, suggestions, and debug validation.

## Important APIs/Data Structures

- `span_lint`, `span_lint_and_help`, `span_lint_and_note`, `span_lint_and_then`, and `span_lint_and_sugg` emit span-bound lint diagnostics.
- `span_lint_hir` and `span_lint_hir_and_then` emit diagnostics at an explicit `HirId`.
- `docs_link` appends Clippy lint documentation links unless disabled by `CLIPPY_DISABLE_DOCS_LINKS`.
- `validate_diag` debug-checks suggestion integrity.

## Control Flow

Simple wrappers delegate to `span_lint_and_then`, which builds a `Diag`, sets the primary message and span, applies caller customization, adds documentation help, validates suggestions in debug builds, and emits through the lint context. HIR-specific wrappers emit through `tcx.emit_node_span_lint` so `allow` and `expect` attributes bind to the highlighted node.

## Dependencies

The module depends on `rustc_errors`, `rustc_lint::{LintContext, LateContext}`, `rustc_hir::HirId`, spans, environment variables, and conditional debug-only diagnostic internals.

## Integration Points

These are the primary diagnostic APIs used throughout Clippy lints. Internal lints such as `COLLAPSIBLE_SPAN_LINT_CALLS` and metadata collection rely on the function names and signatures staying coordinated.

## Risks

Using the non-HIR wrappers for a different highlighted node can make `#[allow]` and `#[expect]` behave unexpectedly. Wrapper signature changes require internal lint updates. Suggestion validation can panic in debug builds if multipart suggestions overlap or contain empty no-op parts.

## Test/Build Signals

UI tests should show correct messages, suggestions, notes, help, lint levels, documentation links, and `#[allow]`/`#[expect]` behavior. Debug builds should catch malformed suggestions before rustc subtree syncs.
