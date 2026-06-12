# Research: sources/rust/tests/ui/drop/drop_elaboration_with_errors2.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: Regression test for #137287

## Important APIs/Data Structures
Primary Rust items: `struct Container`, `trait Trait`, `fn main`, `impl Trait<T> for T`, `impl Trait<T> for defining_scope::Alias<T>`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks.

## Dependencies
Source-level dependencies: mod defining_scope {; use super::*.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
Expected diagnostic annotations: ERROR=4. Representative annotations: ERROR: unconstrained opaque type; ERROR: `impl Trait` in type aliases is unstable; ERROR: mismatched types; ERROR: conflicting implementations of trait `Trait<_>`.
