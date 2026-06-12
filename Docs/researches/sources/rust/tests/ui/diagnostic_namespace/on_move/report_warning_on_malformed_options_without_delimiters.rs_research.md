# Research: sources/rust/tests/ui/diagnostic_namespace/on_move/report_warning_on_malformed_options_without_delimiters.rs

## Purpose
Exercises the `#[diagnostic::on_move]` namespace for move diagnostics and malformed attribute handling.

## Important APIs/Data Structures
Primary Rust items: `struct Foo`, `fn takes_foo`, `fn main`. Important attributes: `#[diagnostic::on_move( //~^ WARN expected a literal or missing delimiter [malformed_diagnostic_attributes]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1, HELP=1, WARN=1. Representative annotations: WARN: expected a literal or missing delimiter [malformed_diagnostic_attributes]; HELP: only literals are allowed as values for the `message`, `note` and `label` options. These options must be separated by a comma; ERROR: use of moved value: `foo`.
