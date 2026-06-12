# Research: sources/rust/tests/ui/diagnostic_namespace/on_unmatch_args/report_warning_on_non_macro.rs

## Purpose
Exercises `#[diagnostic::on_unmatch_args]` customization for macro argument mismatch diagnostics.

## Important APIs/Data Structures
Primary Rust items: `struct Foo`, `fn main`. Important attributes: `#[diagnostic::on_unmatch_args(message = "not allowed here")]`, `#[diagnostic::on_unmatch_args]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: check-pass.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: WARN=1. Representative annotations: WARN: `#[diagnostic::on_unmatch_args]` can only be applied to macro definitions. Build/test controls: check-pass.
