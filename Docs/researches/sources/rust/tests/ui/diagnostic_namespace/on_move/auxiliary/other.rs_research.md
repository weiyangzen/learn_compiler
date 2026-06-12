# Research: sources/rust/tests/ui/diagnostic_namespace/on_move/auxiliary/other.rs

## Purpose
Exercises the `#[diagnostic::on_move]` namespace for move diagnostics and malformed attribute handling.

## Important APIs/Data Structures
Primary Rust items: `struct Foo`. Important attributes: `#[diagnostic::on_move( message = "Foo", label = "Bar", )]`, `#[derive(Debug)]`.

## Control Flow
diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
This auxiliary source is consumed by sibling UI tests rather than acting as the primary diagnostic assertion file.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use.
