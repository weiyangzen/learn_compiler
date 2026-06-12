# Research: sources/rust/tests/ui/drop/auxiliary/edition-2024-macros.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics.

## Important APIs/Data Structures
Primary Rust items: `macro_rules! edition_2024_block`.

## Control Flow
macros or procedural macros are part of the diagnostic surface.

## Dependencies
Compiletest directives: edition:2024. This auxiliary source is consumed by sibling UI tests rather than acting as the primary diagnostic assertion file.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: edition:2024.
