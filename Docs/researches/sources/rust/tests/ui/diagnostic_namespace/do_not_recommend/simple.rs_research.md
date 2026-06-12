# Research: sources/rust/tests/ui/diagnostic_namespace/do_not_recommend/simple.rs

## Purpose
Exercises the `#[diagnostic::do_not_recommend]` namespace and how it suppresses or validates suggestion behavior.

## Important APIs/Data Structures
Primary Rust items: `trait Foo`, `fn needs_foo`, `fn main`, `impl Foo for T where T: Send`. Important attributes: `#[diagnostic::do_not_recommend]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: revisions: current next; ignore-compare-mode-next-solver (explicit revisions); [next] compile-flags: -Znext-solver; reference: attributes.diagnostic.do_not_recommend.intro.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1, NOTE=3. Representative annotations: NOTE: required by a bound in `needs_foo`; NOTE: required by this bound in `needs_foo`; ERROR: the trait bound `*mut (): Foo` is not satisfied; NOTE: the trait `Foo` is not implemented for `*mut ()`. Build/test controls: revisions: current next; ignore-compare-mode-next-solver (explicit revisions); [next] compile-flags: -Znext-solver.
