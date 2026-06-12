# Research: sources/rust/tests/ui/diagnostic_namespace/on_move/on_move_with_format.rs

## Purpose
Exercises the `#[diagnostic::on_move]` namespace for move diagnostics and malformed attribute handling.

## Important APIs/Data Structures
Primary Rust items: `struct Foo`, `struct MyType`, `fn takes_foo`, `fn takes_mytype`, `fn main`. Important attributes: `#[diagnostic::on_move( message = "Foo for {Self}", label = "Bar for {Self}", )]`, `#[derive(Debug)]`, `#[diagnostic::on_move( message="Foo for {X}", label="Bar for {X}", note = "This is `{This}`", )]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: dont-require-annotations: NOTE.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=2, NOTE=3. Representative annotations: NOTE: Bar for Foo; ERROR: Foo for Foo; NOTE: Bar for i32; ERROR: Foo for i32.
