# Research: sources/rust/tests/ui/diagnostic_namespace/suggest_typos.rs

## Purpose
Exercises parsing, validation, and namespace behavior for `#[diagnostic::...]` attributes.

## Important APIs/Data Structures
Primary Rust items: `trait X`, `trait Y`, `trait Z`, `fn main`, `impl X for u8`. Important attributes: `#[diagnostic::onunimplemented]`, `#[diagnostic::un_onimplemented]`, `#[diagnostic::on_implemented]`, `#[diagnostic::dont_recommend]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: reference: attributes.diagnostic.namespace.unknown-invalid-syntax.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=4, HELP=4. Representative annotations: ERROR: unknown diagnostic attribute; HELP: an attribute with a similar name exists; ERROR: unknown diagnostic attribute; HELP: an attribute with a similar name exists.
