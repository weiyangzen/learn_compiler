# Research: sources/rust/tests/ui/diagnostic_namespace/on_unknown/incorrect_format_string.rs

## Purpose
Exercises `#[diagnostic::on_unknown]` validation and formatting for unresolved-name diagnostics.

## Important APIs/Data Structures
Primary Rust items: `fn main`. Important attributes: `#[diagnostic::on_unknown(message = "foo {}")]`, `#[diagnostic::on_unknown(message = "foo {A}")]`, `#[diagnostic::on_unknown]`, `#[diagnostic::on_unknown(label = "foo {}")]`, `#[diagnostic::on_unknown(label = "foo {A}")]`, `#[diagnostic::on_unknown(note = "foo {}")]`, `#[diagnostic::on_unknown(note = "foo {Self} {ItemContext} {Trait} {A}")]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Source-level dependencies: use std::does_not_exist; use std::does_not_exist2; use std::does_not_exist3; use std::does_not_exist4; use std::does_not_exist5; use std::does_not_exist6.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=6, WARN=9. Representative annotations: WARN: : positional arguments are not permitted in diagnostic attributes; ERROR: : foo {}; WARN: : this format argument is not allowed in `#[diagnostic::on_unknown]`; ERROR: : foo {A}.
