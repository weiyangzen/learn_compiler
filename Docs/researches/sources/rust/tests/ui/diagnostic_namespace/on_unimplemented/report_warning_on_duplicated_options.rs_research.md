# Research: sources/rust/tests/ui/diagnostic_namespace/on_unimplemented/report_warning_on_duplicated_options.rs

## Purpose
Exercises `#[diagnostic::on_unimplemented]` customization for trait obligation diagnostics.

## Important APIs/Data Structures
Primary Rust items: `trait Foo`, `fn takes_foo`, `fn main`. Important attributes: `#[diagnostic::on_unimplemented( message = "first message", label = "first label", note = "custom note" )]`, `#[diagnostic::on_unimplemented( message = "second message", //~^WARN `message` is ignored due to previous definition of `message` label = "second label", //~^WARN `label` is ignored due to previous definition of `label` note = "second note" )]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: reference: attributes.diagnostic.on_unimplemented.repetition.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1, WARN=2. Representative annotations: WARN: `message` is ignored due to previous definition of `message`; WARN: `label` is ignored due to previous definition of `label`; ERROR: first message.
