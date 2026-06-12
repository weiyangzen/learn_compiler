# Research: sources/rust/tests/ui/diagnostic_namespace/on_unimplemented/error_is_shown_in_downstream_crates.rs

## Purpose
Exercises `#[diagnostic::on_unimplemented]` customization for trait obligation diagnostics.

## Important APIs/Data Structures
Primary Rust items: `fn take_foo`, `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: aux-build:other.rs; reference: attributes.diagnostic.on_unimplemented.intro. Source-level dependencies: compiletest: aux-build:other.rs; extern crate other; use other::Foo.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1. Representative annotations: ERROR: Message. Build/test controls: aux-build:other.rs.
