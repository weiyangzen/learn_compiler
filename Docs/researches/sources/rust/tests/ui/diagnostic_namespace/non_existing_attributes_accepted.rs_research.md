# Research: sources/rust/tests/ui/diagnostic_namespace/non_existing_attributes_accepted.rs

## Purpose
Exercises parsing, validation, and namespace behavior for `#[diagnostic::...]` attributes.

## Important APIs/Data Structures
Primary Rust items: `trait Bar`, `struct Foo`, `fn main`. Important attributes: `#[diagnostic::non_existing_attribute]`, `#[diagnostic::non_existing_attribute(with_option = "foo")]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: check-pass; reference: attributes.diagnostic.namespace.unknown-invalid-syntax.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: WARN=2. Representative annotations: WARN: unknown diagnostic attribute; WARN: unknown diagnostic attribute. Build/test controls: check-pass.
