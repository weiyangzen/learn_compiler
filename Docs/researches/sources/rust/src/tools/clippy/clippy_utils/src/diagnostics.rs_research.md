# Research: sources/rust/src/tools/clippy/clippy_utils/src/diagnostics.rs

## Purpose
This module wraps rustc diagnostic emission for Clippy lints, adding consistent docs links, lint-level handling guidance, and validation of suggestions in debug builds.

## Important APIs/Data Structures
Public APIs include `span_lint`, `span_lint_and_help`, `span_lint_and_note`, `span_lint_and_then`, `span_lint_hir`, `span_lint_hir_and_then`, and `span_lint_and_sugg`. Private helpers are `docs_link` and debug-only `validate_diag`.

## Control Flow
Simple wrappers delegate to `span_lint_and_then` or `span_lint_hir_and_then`. `span_lint_and_then` builds a custom diagnostic decorator, sets the primary message and span, invokes the caller closure, appends a Clippy docs link unless disabled by environment, and validates suggestions in debug builds. HIR-specific variants emit against an explicit `HirId`.

## Dependencies
The file depends on rustc errors, lint contexts, spans, HIR IDs, environment variables, and debug-only suggestion internals.

## Integration Points
Almost every Clippy lint uses these wrappers. The internal `collapsible_span_lint_calls` lint depends on the wrapper signatures remaining synchronized, as noted in comments.

## Risks
Using non-HIR-specific wrappers with the wrong node can make `#[allow]` or `#[expect]` ineffective. Signature changes require updates to metadata collection and internal lint logic.

## Test/Build Signals
UI output should include expected help/note/suggestion formatting and docs links. Debug builds can catch malformed overlapping or empty suggestion spans.
