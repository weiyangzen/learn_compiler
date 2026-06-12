# Research: sources/rust/tests/ui/diagnostic_namespace/do_not_recommend/malformed-diagnostic-attributes-if-expression.rs

## Purpose
Exercises the `#[diagnostic::do_not_recommend]` namespace and how it suppresses or validates suggestion behavior.

## Important APIs/Data Structures
Primary Rust items: `trait Foo`, `fn main`, `impl Foo for ()`. Important attributes: `#[diagnostic::do_not_recommend(if not_accepted)]`, `#[diagnostic::do_not_recommend]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: check-pass; reference: attributes.diagnostic.do_not_recommend.syntax.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: WARN=1. Representative annotations: WARN: `#[diagnostic::do_not_recommend]` does not expect any arguments. Build/test controls: check-pass.
