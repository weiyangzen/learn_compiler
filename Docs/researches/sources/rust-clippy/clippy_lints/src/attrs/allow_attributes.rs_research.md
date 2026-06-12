# Research: sources/rust-clippy/clippy_lints/src/attrs/allow_attributes.rs

## Purpose
This file implements the per-attribute check for the `ALLOW_ATTRIBUTES` lint, encouraging `#[expect]` instead of outer `#[allow]`.

## Important APIs/data structures
The public function `check(cx, attr)` inspects a `rustc_ast::Attribute`. It uses `AttributeExt::path_span`, `AttrStyle`, `span_lint_and_then`, and `Applicability::MachineApplicable`.

## Control flow
The check skips external macros and proc-macro-originated attributes, requires an outer attribute, obtains the path span, and suggests replacing the path token with `expect`.

## Dependencies
It depends on the parent attrs module defining `ALLOW_ATTRIBUTES`, rustc AST attributes, and Clippy proc-macro detection.

## Integration points
Called from the broader attrs lint pass when visiting attributes.

## Risks
It only rewrites the path token and assumes an `allow` attribute shape selected by the caller.

## Test/build signals
UI tests should cover outer allow attributes, inner attributes, macro-originated attributes, and the machine-applicable replacement.
