# Research: sources/rust/tests/ui/diagnostic_namespace/on_unimplemented/multiple_notes.rs

## Purpose
Exercises `#[diagnostic::on_unimplemented]` customization for trait obligation diagnostics.

## Important APIs/Data Structures
Primary Rust items: `trait Foo`, `trait Bar`, `fn takes_foo`, `fn takes_bar`, `fn main`. Important attributes: `#[diagnostic::on_unimplemented(message = "Foo", label = "Bar", note = "Baz", note = "Boom")]`, `#[diagnostic::on_unimplemented(message = "Bar", label = "Foo", note = "Baz")]`, `#[diagnostic::on_unimplemented(note = "Baz2")]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: reference: attributes.diagnostic.on_unimplemented.note-repetition.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=2. Representative annotations: ERROR: Foo; ERROR: Bar.
