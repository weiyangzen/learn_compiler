# Research: sources/rust/tests/ui/diagnostic_namespace/on_const/auxiliary/non_const_impl.rs

## Purpose
Exercises `#[diagnostic::on_const]` customization for const-context diagnostics.

## Important APIs/Data Structures
Primary Rust items: `struct X`, `impl PartialEq for X`. Important attributes: `#[diagnostic::on_const( message = "their message", label = "their label", note = "their note", note = "their other note" )]`.

## Control Flow
`for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
This auxiliary source is consumed by sibling UI tests rather than acting as the primary diagnostic assertion file.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use.
