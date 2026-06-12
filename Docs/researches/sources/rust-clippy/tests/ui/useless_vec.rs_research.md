# Research: sources/rust-clippy/tests/ui/useless_vec.rs

## Purpose
Exercises detection of `vec!` allocations that are only used as slices, arrays, or iterated fixed data.

## Important APIs/Data Structures
Primary lint: `clippy::useless_vec`. Uses `vec!`, slice-taking helpers, mutable slice helpers, `Vec`-taking controls, `Line`, `Rc`, macro-generated vectors, and MSRV attributes.

## Control Flow
`main` and issue functions mix linting cases such as `&vec![]`, `for _ in vec![]`, `.iter().sum()`, and slice-only mutation with controls requiring real `Vec` ownership, size thresholds, non-Copy repetition, and macro ownership.

## Dependencies
Depends on allocation behavior, slice coercions, Clippy configuration such as `too_large_for_stack`, and Rustfix applicability.

## Integration Points
Validates lint suggestions across macro forms, repeat syntax, loop desugaring, MSRV for array iteration, and macro argument ownership.

## Risks
Replacing with arrays can change type annotations, ownership, stack size, or non-Copy semantics.

## Test/Build Signals
`cargo uitest` checks expected `useless_vec` diagnostics and fix applicability where enabled.
