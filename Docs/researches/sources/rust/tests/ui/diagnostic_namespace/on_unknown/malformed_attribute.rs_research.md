# Research: sources/rust/tests/ui/diagnostic_namespace/on_unknown/malformed_attribute.rs

## Purpose
Exercises `#[diagnostic::on_unknown]` validation and formatting for unresolved-name diagnostics.

## Important APIs/Data Structures
Primary Rust items: `fn main`. Important attributes: `#[diagnostic::on_unknown]`, `#[diagnostic::on_unknown(foo = "bar", message = "foo")]`, `#[diagnostic::on_unknown(label = "foo", label = "bar")]`, `#[diagnostic::on_unknown(message = "Foo", message = "Bar")]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Source-level dependencies: use std::str::FromStr; use std::str::Bytes; use std::str::Chars; use std::str::NotExisting.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1, WARN=4. Representative annotations: WARN: missing options for `diagnostic::on_unknown` attribute; WARN: malformed `diagnostic::on_unknown` attribute; WARN: `label` is ignored due to previous definition of `label`; WARN: `message` is ignored due to previous definition of `message`.
