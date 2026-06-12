# Research: sources/rust/tests/ui/diagnostic_namespace/on_unimplemented/do_not_fail_parsing_on_invalid_options_1.rs

## Purpose
Exercises `#[diagnostic::on_unimplemented]` customization for trait obligation diagnostics.

## Important APIs/Data Structures
Primary Rust items: `trait Foo`, `struct Bar`, `trait Baz`, `trait Boom`, `trait _Self`, `trait Doom`, `trait Whatever`, `trait Test`, `fn take_foo`, `fn take_baz`, `fn take_boom`, `fn take_whatever`, ... . Important attributes: `#[diagnostic::on_unimplemented(unsupported = "foo")]`, `#[diagnostic::on_unimplemented(message = "Baz")]`, `#[diagnostic::on_unimplemented]`, `#[diagnostic::on_unimplemented(message = "Boom", unsupported = "Bar")]`, `#[diagnostic::on_unimplemented(message = "Boom", on(Self = "i32", message = "whatever"))]`, `#[diagnostic::on_unimplemented(message = "Boom", on(_Self = "i32", message = "whatever"))]`, `#[diagnostic::on_unimplemented = "boom"]`, `#[diagnostic::on_unimplemented(message = "{DoesNotExist}")]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: reference: attributes.diagnostic.on_unimplemented.syntax; reference: attributes.diagnostic.on_unimplemented.unknown-keys.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=5, WARN=8. Representative annotations: WARN: malformed `diagnostic::on_unimplemented` attribute; WARN: `#[diagnostic::on_unimplemented]` can only be applied to trait definitions; WARN: malformed `diagnostic::on_unimplemented` attribute; WARN: malformed `diagnostic::on_unimplemented` attribute.
