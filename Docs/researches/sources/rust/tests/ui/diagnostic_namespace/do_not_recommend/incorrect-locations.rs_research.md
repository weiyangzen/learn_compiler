# Research: sources/rust/tests/ui/diagnostic_namespace/do_not_recommend/incorrect-locations.rs

## Purpose
Exercises the `#[diagnostic::do_not_recommend]` namespace and how it suppresses or validates suggestion behavior.

## Important APIs/Data Structures
Primary Rust items: `const CONST`, `static STATIC`, `type Type`, `enum Enum`, `fn fun`, `struct Struct`, `trait Trait`, `fn main`, `impl Enum`, `impl Trait for i32`. Important attributes: `#[diagnostic::do_not_recommend]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: check-pass; revisions: current next; ignore-compare-mode-next-solver (explicit revisions); [next] compile-flags: -Znext-solver; reference: attributes.diagnostic.do_not_recommend.allowed-positions.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: WARN=9. Representative annotations: WARN: `#[diagnostic::do_not_recommend]` can only be placed; WARN: `#[diagnostic::do_not_recommend]` can only be placed; WARN: `#[diagnostic::do_not_recommend]` can only be placed; WARN: `#[diagnostic::do_not_recommend]` can only be placed. Build/test controls: check-pass; revisions: current next; ignore-compare-mode-next-solver (explicit revisions); [next] compile-flags: -Znext-solver.
