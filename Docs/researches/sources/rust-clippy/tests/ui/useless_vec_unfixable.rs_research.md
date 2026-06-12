# Research: sources/rust-clippy/tests/ui/useless_vec_unfixable.rs

## Purpose
Regression test where a `vec!` allocation is linted but rustfix should not suggest a mechanical edit because comments inside the macro span complicate rewriting.

## Important APIs/Data Structures
Primary lint: `clippy::useless_vec`. Defines a single `foo` function with a commented multiline `vec!` literal.

## Control Flow
The local vector initialization triggers the lint, but `//@no-rustfix` declares that no automated suggestion should be applied.

## Dependencies
Depends on Clippy UI comments and rustfix applicability classification.

## Integration Points
Protects the lint suggestion machinery for comment-preserving macro rewrites.

## Risks
An overconfident fix could drop or move comments and damage source formatting.

## Test/Build Signals
UI run expects a diagnostic but no rustfix output.
