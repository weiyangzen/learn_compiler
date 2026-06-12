# Research: sources/rust/tests/ui/drop/if-let-rescope-borrowck-suggestions.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics.

## Important APIs/Data Structures
Primary Rust items: `struct Droppy`, `fn do_something`, `fn main`, `impl Drop for Droppy`, `impl Droppy`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `if let` paths test pattern matching and temporary/drop scopes; looping constructs exercise parser or control-flow diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: edition: 2024; compile-flags: -Z validate-mir.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
Expected diagnostic annotations: ERROR=3. Representative annotations: ERROR: : temporary value dropped while borrowed; ERROR: : temporary value dropped while borrowed; ERROR: : temporary value dropped while borrowed. Build/test controls: edition: 2024; compile-flags: -Z validate-mir.
