# Research: sources/rust/tests/ui/delegation/explicit-paths.rs

## Purpose
This negative test exercises explicit delegation path resolution in free functions, inherent impls, trait impls, trait definitions, and type-mismatch cases.

## Important APIs/Data Structures
`Trait` defines `foo1` and `foo2`; `F` implements it; `S(F)` is the delegated wrapper. `to_reuse::foo3` and inherent `F::foo4` provide additional path cases.

## Control Flow
Compilation enters separate modules that attempt valid and invalid `reuse` forms. The invalid cases reference nonexistent `S::foo4`, private/inapplicable `F::foo4`, nonmember trait methods, and `S2` without a trait impl.

## Dependencies
It uses edition 2015 and `fn_delegation`.

## Integration Points
The test connects path resolution, trait member validation, inherent method visibility, conflicting impl detection, and receiver type checking.

## Risks
Because multiple modules intentionally overlap impls, diagnostic changes may cascade. Edition 2015 path behavior is part of the coverage.

## Test/Build Signals
Expected signal is compile failure with annotated errors for missing functions, nonmembers, mismatched types, unsatisfied trait bound, and conflicting `Trait for S` implementation.
