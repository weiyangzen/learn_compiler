# Research: sources/rust/tests/ui/diagnostic_namespace/on_unimplemented/broken_format.rs

## Purpose
Exercises `#[diagnostic::on_unimplemented]` customization for trait obligation diagnostics.

## Important APIs/Data Structures
Primary Rust items: `trait ImportantTrait1`, `trait ImportantTrait2`, `trait ImportantTrait3`, `trait ImportantTrait4`, `trait ImportantTrait5`, `trait ImportantTrait6`, `fn check_1`, `fn check_2`, `fn check_3`, `fn check_4`, `fn check_5`, `fn check_6`, ... . Important attributes: `#[diagnostic::on_unimplemented(message = "{{Test } thing")]`, `#[diagnostic::on_unimplemented(message = "Test {}")]`, `#[diagnostic::on_unimplemented(message = "Test {1:}")]`, `#[diagnostic::on_unimplemented(message = "Test {Self:123}")]`, `#[diagnostic::on_unimplemented(message = "Test {Self:!}")]`, `#[diagnostic::on_unimplemented(message = "Test {Self:}")]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: reference: attributes.diagnostic.on_unimplemented.invalid-string.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=6, WARN=7. Representative annotations: WARN: unmatched `}` found; WARN: positional arguments are not permitted in diagnostic attributes; WARN: indexed format arguments are not permitted in diagnostic attributes; WARN: format specifiers are not permitted in diagnostic attributes [malformed_diagnostic_format_literals].
